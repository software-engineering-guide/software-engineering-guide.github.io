# 4.8 Kryptografie a správa klíčů

## Přehled a motivace

Téměř každý systém, který stavíte, už dnes závisí na [kryptografii](https://en.wikipedia.org/wiki/Cryptography), praxi ochrany informací matematickými technikami, aby je mohly číst nebo jim věřit jen zamýšlené strany. Váš webový provoz běží šifrovanými kanály, hesla jsou hashovaná, aktualizace softwaru podepsané a zákaznická data leží na disku zašifrovaná. Dobrou zprávou pro většinu inženýrů je, že po vás nikdo nechce nic z toho vymýšlet. Těžká není matematika. Těžké je správně používat prověřené stavební prvky a především spravovat klíče, na nichž tyto prvky závisejí.

Tato kapitola je napsána pro inženýry, kteří nejsou kryptografové, což jsme téměř všichni. Potřebujete dost porozumění, abyste dělali rozumné volby, věděli, co každý nástroj zaručuje, a vyhnuli se chybám, které ze silných algoritmů dělají falešnou útěchu. Kapitola 4.3 (bezpečnost infrastruktury a cloudu) zmiňuje šifrování a správu klíčů jen okrajově; tady jdeme hlouběji do toho, co šifrovat, jak a jak provozovat životní cyklus klíčů, díky němuž to je skutečné.

U velkých podniků se kryptografie rozlézá tisíci službami, certifikáty a klíči a jediný vypršelý certifikát nebo ztracený klíč mohou shodit kritický systém nebo vystavit úložiště dat. U státu je kryptografie často nařízená, validovaná a auditovaná, s pravidly klasifikace dat, která přesně určují, které klíče chrání která tajemství a kdo je smí držet. V obou prostředích se opakuje totéž selhání: dobré algoritmy zmařené nedbalou správou klíčů.

## Klíčové zásady

- **Nevymýšlejte vlastní kryptografii.** Používejte prověřené, široce zkontrolované knihovny a standardní algoritmy. Nová schémata selhávají způsoby, které zachytí jen odborníci.
- **Algoritmy jsou ta snadná část; klíče ta těžká.** V životním cyklu klíče žije většina skutečných selhání.
- **Vězte, co který primitiv zaručuje.** Důvěrnost, integrita a autenticita jsou různé vlastnosti vyžadující různé nástroje.
- **Šifrujte při přenosu i v klidu ve výchozím stavu.** Ochranu udělejte standardem, ne volbou navíc.
- **Oddělte péči o klíče od přístupu k datům.** Kdo spravuje klíč, neměl by automaticky umět číst data, která chrání.
- **Počítejte se změnou.** Algoritmy slábnou, klíče unikají a standardy se vyvíjejí. Na rotaci a migraci stavějte od prvního dne.
- **Kde na tom záleží, upřednostňujte validované implementace.** Pro regulovanou a státní práci volte moduly s uznanou validací.

## Doporučení

### Nevymýšlejte vlastní kryptografii

Toto je zlaté pravidlo a stojí za to uvést ho jako první. Nikdy nenavrhujte vlastní šifrovací algoritmus, nevymýšlejte vlastní protokol ani ručně neimplementujte primitiv podle článku. Fungující kryptografie vypadá jednoduše a skrývá jemné způsoby selhání (postranní kanály přes časování, padding oracle, slabou náhodnost), které přežijí jen po letech odborné kontroly. Používejte zavedené knihovny, jako je standardní kryptografický modul vaší platformy nebo uznávaná knihovna, a na nejvyšší dostupné úrovni abstrakce. Sáhněte po režimech autentizovaného šifrování a „snadných“ rozhraních, která z bezpečné volby dělají výchozí, místo abyste skládali nízkoúrovňové díly sami.

### Primitiv volte podle záruky, kterou potřebujete

Různé nástroje poskytují různé záruky a jejich záměna je častá a nebezpečná chyba. Naučte se tři hlavní rodiny.

- **[Symetrická](https://en.wikipedia.org/wiki/Symmetric-key_algorithm) kryptografie** používá jeden sdílený tajný klíč k šifrování i dešifrování. Je rychlá a chrání **důvěrnost**, ale obě strany už musejí klíč sdílet. Standardním tahounem je AES.
- **[Kryptografie s veřejným klíčem](https://en.wikipedia.org/wiki/Public-key_cryptography)** používá matematicky provázaný pár klíčů: veřejný, který může mít kdokoli, a soukromý, který držíte v tajnosti. Řeší distribuci klíčů a umožňuje **digitální podpisy**, které prokazují **autenticitu** (kdo to poslal) a **integritu** (že to nebylo pozměněno).
- **[Kryptografická hashovací funkce](https://en.wikipedia.org/wiki/Cryptographic_hash_function)** vytváří otisk dat pevné velikosti a poskytuje kontrolu **integrity**. Hashování je jednosměrné a není šifrováním. K ukládání hesel použijte pomalou, solenou funkci pro hashování hesel, nikdy obyčejný rychlý hash (viz kapitola 4.2 o aplikační bezpečnosti).

Praktická lekce: šifrování data skryje, ale neprokáže, kdo je poslal, a hash odhalí manipulaci, ale nic neskryje. Většina skutečných systémů je kombinuje, a právě proto byste se měli opřít o knihovny, které je správně spojují.

### Šifrujte při přenosu aktuálním TLS

Chraňte každý síťový skok pomocí [Transport Layer Security](https://en.wikipedia.org/wiki/Transport_Layer_Security) (TLS), protokolu zabezpečujícího data při pohybu mezi systémy. Vyžadujte moderní verze TLS, zastaralé vypněte, volte silné šifrové sady a certifikáty řádně ověřujte, místo abyste kontroly vypínali, „aby to fungovalo“. Šifrujte i vnitřní provoz mezi službami, nejen veřejný okraj, protože postoj nulové důvěry předpokládá, že vnitřní síť je nepřátelská. Vydávání a obnovu certifikátů automatizujte, aby TLS bylo všude nenáročným výchozím stavem.

### Šifrujte v klidu obálkovým šifrováním

Uložená data šifrujte ve výchozím stavu: databáze, objektová úložiště, zálohy i logy. Standardním vzorem je **obálkové šifrování**, kde **klíč pro šifrování dat (DEK)** šifruje samotná data a **klíč pro šifrování klíčů (KEK)** držený ve službě správy klíčů šifruje DEK. Umožňuje to rotovat hlavní klíč bez opětovného šifrování terabajtů dat a mocný kořenový klíč zůstává uvnitř zpevněné hranice. Vedle dat ukládejte jen zabalený DEK a ten při použití stáhněte a rozbalte.

### Životní cyklus klíčů provozujte záměrně

Životní cyklus klíče je skutečně těžkou částí kryptografie a místem, odkud pochází většina průniků a výpadků. Každou fázi spravujte s rozmyslem:

- **Generování:** klíče vytvářejte ze silného zdroje náhody a s přiměřenou silou.
- **Distribuce:** dostaňte klíče k systémům, které je potřebují, aniž je vystavíte v kódu, konfiguračních souborech nebo chatu.
- **Rotace:** klíče vyměňujte podle plánu a buďte schopni je rychle rotovat při podezření na kompromitaci.
- **Odvolání:** kompromitovaný klíč nebo certifikát rychle zneplatněte a zajistěte, aby systémy odvolání ctily.
- **Zničení:** starý klíčový materiál bezpečně vyřaďte, aby ho nešlo obnovit.

K centralizaci použijte **službu správy klíčů (KMS)** a pro klíče s nejvyššími nároky [hardwarový bezpečnostní modul](https://en.wikipedia.org/wiki/Hardware_security_module) (HSM), zařízení odolné proti manipulaci, které klíče generuje a střeží, takže nikdy neodejdou v čitelné podobě. Oddělte, kdo smí klíče spravovat, od toho, kdo smí číst chráněná data, aby péče o klíče vynucovala oddělení povinností. Přímo to souvisí s pravidly klasifikace a péče v kapitole 4.5 (soukromí a ochrana dat).

### Rozlišujte správu tajemství a správu klíčů

Obojí se překrývá, ale není to totéž. **Správa klíčů** řídí kryptografické klíče a jejich životní cyklus, obvykle uvnitř KMS nebo HSM, které kryptografické operace provádějí za vás, takže surový klíč nikdy neodejde. **Správa tajemství** řídí aplikační přihlašovací údaje (hesla k databázím, tokeny API, certifikáty), které služby potřebují získat a používat v čitelné podobě, obvykle z trezoru tajemství s krátkodobým, auditovaným přístupem. Pro klíče použijte KMS, pro přihlašovací údaje správce tajemství a ani jedno nikdy nevkládejte do zdrojového kódu ani do souborů prostředí zapsaných do správy verzí.

### Automatizujte PKI a životní cykly certifikátů

**Infrastruktura veřejných klíčů (PKI)** je soustava certifikačních autorit, certifikátů a řetězců důvěry, která váže veřejné klíče k identitám. Ve velkém měřítku je dominantním rizikem PKI překvapivé vypršení certifikátu, které shodí službu. Udržujte inventář všech certifikátů, sledujte expirace a automatizujte vydávání i obnovu, aby si nikdo nemusel nic pamatovat. Krátkodobé certifikáty obnovované automaticky jsou bezpečnější než dlouhodobé hýčkané ručně, protože automatizace odstraňuje lidský jediný bod selhání. Standardní protokoly zde podporují interoperabilitu napříč dodavateli (kapitola 3.8 o interoperabilitě a otevřených standardech).

### Stavějte na kryptografické agilitě a postkvantové migraci

Algoritmy v čase slábnou a standardy se posouvají. **Kryptografická agilita** znamená navrhovat systémy tak, abyste mohli algoritmy a délky klíčů vyměnit bez bolestivého přepisu: kryptografii abstrahujte za malé rozhraní, šifrovaná data verzujte, abyste věděli, který algoritmus je vytvořil, a veďte inventář toho, co kde používáte. Teď na tom záleží kvůli [postkvantové kryptografii](https://en.wikipedia.org/wiki/Post-quantum_cryptography), nové rodině algoritmů navržených odolávat budoucím kvantovým počítačům. Protivníci mohou šifrovaná data sbírat dnes a dešifrovat později, takže dlouhodobá tajemství potřebují migrační plán. Panikařit nemusíte, ale měli byste znát svůj inventář a být připraveni přijmout standardizované postkvantové algoritmy, jak je budou platformy dodávat.

### Kde je to vyžadováno, upřednostňujte validované implementace

U regulovaných a státních systémů nestačí použít silný algoritmus; implementace musí být validovaná. **FIPS 140** (Federal Information Processing Standard 140) je americký standard pro validaci kryptografických modulů a mnoho smluv vyžaduje kryptografii validovanou podle FIPS. Státní práce se může řídit i národními pokyny, například sadou Commercial National Security Algorithm (CNSA) agentury NSA pro utajované systémy. Zjistěte, který režim platí, dřív než začnete stavět, protože pozdější dodatečné nasazení validovaných modulů je drahé. Souvisí to s důkazy souladu a správou (kapitola 4.6).

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| KMS spravované poskytovatelem | Snadné, integrované, nízká provozní zátěž | Péči má poskytovatel; méně přímé kontroly |
| Klíče spravované zákazníkem / HSM | Plná péče, splňuje přísné mandáty | Provozní režie, riziko ztráty klíčů |
| Automatizované krátkodobé certifikáty | Žádná překvapivá vypršení, rychlé odvolání | Vyžaduje investici do automatizace předem |
| Dlouhodobé certifikáty | Jednoduché, méně pohyblivých částí | Ručně spravované expirace způsobují výpadky |
| Obálkové šifrování | Levná rotace klíčů, chrání hlavní klíč | Víc pohyblivých částí k pochopení |
| Kryptografická agilita předem | Levné budoucí migrace | Abstrakce a návrhové úsilí navíc teď |
| Brzké přijetí postkvantové kryptografie | Chrání dlouhodobá tajemství | Nevyzrálé nástroje, větší klíče, jisté riziko |

Ústředním napětím je kontrola versus provozní zátěž. Držet vlastní klíče v HSM dává maximální péči a splňuje nejpřísnější mandáty, ale vyžaduje odbornost a vytváří nové katastrofické riziko: ztratíte klíč a ztratíte data, nenávratně. Služby spravované poskytovatelem tuto zátěž odstraňují, ale péči svěřují poskytovateli. Vyřešte to vrstvením: pro většinu systémů spravované služby s rozumnými výchozími hodnotami a klíče spravované zákazníkem a HSM rezervujte pro data nejvyšší klasifikace, kde dodatečná kontrola stojí za náklady i riziko.

## Otázky k diskusi s týmem

1. **Máte úplný inventář klíčů, certifikátů a algoritmů, na které spoléháte?** Co nevidíte, nemůžete rotovat, migrovat ani auditovat a většina organizací zjistí, že má po službách rozházeno mnohem víc kryptografického materiálu, než kdo sleduje. Inventář je předpokladem každého dalšího rozhodnutí: na něm závisí sledování expirací certifikátů, rotace klíčů, vymezení rozsahu FIPS i postkvantové plánování. Přineste seznam současných certifikátů a dat jejich vypršení a ptejte se, kdo každý vlastní a co se rozbije, když vyprší. U velkého souboru je poctivá odpověď obvykle, že žádný jediný zdroj pravdy neexistuje, a jeho vybudování je krok s největší pákou. Neumíte-li dnes svou kryptografii vyjmenovat, jsou agilita a rotace přáními, ne schopnostmi.

2. **Dokážete kompromitovaný klíč rychle rotovat nebo odvolat a už jste to někdy nacvičili?** Rotace a odvolání jsou části životního cyklu klíče, na kterých záleží jen pod tlakem, a týmy běžně při incidentu zjistí, že klíč je natvrdo zapsaný na tuctu míst nebo že se odvolání ve skutečnosti nepropaguje. Stanovte cílovou dobu rotace klíče a odvolání certifikátu a pak si ji nacvičte dřív, než ji budete potřebovat. Přineste příběh posledního vystavení přihlašovacího údaje a projděte, co rotace v praxi vyžadovala. U podnikových a státních systémů může nenacvičená rotace znamenat volbu mezi dlouhou expozicí a vlastnoručně způsobeným výpadkem. Nebyla-li rotace nikdy otestována, předpokládejte, že nefunguje.

3. **Kde leží péče o klíče a vynucuje oddělení povinností?** Ten, kdo může spravovat klíč, a ten, kdo může číst data, která chrání, by neměl být tentýž člověk, protože sloučení těchto pravomocí potichu maří smysl šifrování v klidu. Tato volba také určuje, zda použijete klíče spravované poskytovatelem, klíče spravované zákazníkem nebo HSM, každé s jinou kontrolou a jiným provozním rizikem. Přineste současné politiky klíčů a zkontrolujte, zda některá jediná identita může klíč spravovat i přistupovat k čitelnému textu za ním, což je častá tichá mezera. U regulovaných a utajovaných dat mohou pravidla péče určovat klasifikace dat (kapitola 4.5) a mandát. Nejsou-li péče a přístup odděleny, vaše šifrování vás chrání méně, než dashboard napovídá.

4. **Jak byste se zotavili, kdyby se ztratil nebo byl zničen hlavní klíč chránící vaše obálkové šifrování?** Klíče spravované zákazníkem a HSM vám dávají péči, ale předávají i nový katastrofický způsob selhání: ztratíte-li klíč pro šifrování klíčů, každý klíč pro šifrování dat, který balí, se stane trvale nečitelným a s ním i data za ním. Postavte to proti opačnému riziku příliš široké zálohy, která potichu znovu vytvoří právě ten problém péče, který jste chtěli vyřešit. Přineste současná opatření zálohy a úschovy klíčů, plochu dopadu každého hlavního klíče a doklad, že obnova byla skutečně provedena, ne jen zdokumentována. U podnikových a státních souborů to navažte na pravidla klasifikace dat: nejcitlivější klíče často zakazují nedbalé kopie, proto musí být obnova navržena záměrně, testována podle plánu a sladěna s případným regulačním požadavkem prokázat, že vyřazený klíčový materiál byl zničen.

5. **Jak jsou vaše systémy připravené na postkvantovou migraci a která dlouhodobá tajemství byste migrovali nejdřív?** Protivníci mohou dnes sbírat šifrovaný provoz a archivy a dešifrovat je, až kvantové počítače dozrají, takže každé tajemství, které musí zůstat důvěrné léta, je už vystaveno budoucnosti, kterou nevidíte. Soupeřícím tlakem je, že postkvantové nástroje jsou stále mladé, klíče větší a příliš brzký přesun riskuje sázku na algoritmus, který se před ustálením posune. Přineste kryptografický inventář, seznam tajemství seřazený podle toho, jak dlouho musejí zůstat důvěrná, a poctivý odhad, zda vaše architektura umí vyměnit algoritmy bez přepisu. U státní a regulované práce to záznamy s mandátem důvěrnosti na desítky let dělají konkrétním, ne teoretickým, a zadávání zakázek může brzy vyžadovat zdokumentovaný migrační plán a podporu standardizovaných postkvantových algoritmů.

6. **Když regulace vyžaduje validovanou kryptografii, víte přesně, které moduly jsou v rozsahu a zda vyhovují?** Použít silný algoritmus není totéž jako použít validovanou implementaci a týmy běžně pozdě zjistí, že knihovna, běhové prostředí jazyka nebo cloudová služba nespadají do hranice FIPS 140, kterou smlouva vyžaduje. Napětí je, že validované moduly mohou v možnostech i rychlosti zaostávat za aktuálními knihovnami, takže jejich volba omezuje váš zásobník způsoby, na kterých v inženýrství záleží. Přineste seznam kryptografických modulů, které každý regulovaný systém skutečně volá, validační certifikáty, které je pokrývají, a konkrétní platný mandát (FIPS 140, CNSA nebo odvětvové pravidlo). U podnikových a státních programů to rozhodněte, než začnete stavět, protože dodatečné nasazení validovaných modulů a opětovná autorizace systému po činu jsou drahé, pomalé a často vynutí přepracování právě těch komponent, které jste považovali za hotové.

## Pohled podle sektoru

**Startup.** Zcela se opřete o prověřené výchozí hodnoty své platformy a na vlastní kryptografii nevěnujte žádný inženýrský čas. Zapněte spravované šifrování v klidu, TLS ukončujte s automaticky obnovovanými certifikáty, hesla hashujte standardní pomalou funkcí a tajemství držte ve správci tajemství platformy, ne v repozitáři. Jediným vaším návrhovým rozhodnutím je tenké rozhraní kolem hrstky polí, která šifrujete v aplikaci, aby budoucí odchod od klíčů spravovaných poskytovatelem nebyl přepisem.

**Malá firma.** Nemáte kryptografa a o provoz HSM moc nestojíte, proto si péči kupte, nestavte: použijte KMS a správce tajemství spravované poskytovatelem, které přicházejí s vaším cloudem nebo nástroji SaaS. Rámujte to jako hygienu, tedy žádné klíče v kódu, šifrování zapnuté všude ve výchozím stavu a sledované expirace certifikátů, aby nic nevypršelo překvapivě. Klíče spravované zákazníkem si rezervujte pro vzácná data, u nichž je smlouva nebo regulátor skutečně vyžadují.

**Podnik.** Problémem je měřítko a konzistence napříč tisíci službami, certifikáty a klíči. Provozujte centralizované KMS s obálkovým šifrováním, automatizujte celý životní cyklus certifikátů, aby se žádná expirace nehýčkala ručně, a udržujte jediný kryptografický inventář, který napájí rotaci, vymezení FIPS a postkvantové plánování. Oddělte péči o klíče od přístupu k datům jako kontrolu v celé organizaci a šifrování udělejte platformovou schopností, kterou každý tým zdědí, ne úkolem, který si každý tým vymýšlí znovu.

**Státní správa.** Zadávání zakázek, validace a audit utvářejí každou volbu. Používejte moduly validované podle FIPS 140 a u utajovaných systémů se řiďte národními pokyny jako CNSA, péči o klíče vážte na klasifikaci dat, aby nejcitlivější klíče držel prověřený personál pod přísným oddělením povinností, a vytvářejte průběžné důkazy validované kryptografie pro probíhající autorizaci. Zdokumentujte postkvantový migrační plán pro záznamy, které musejí zůstat důvěrné desítky let, a od dodavatelů vyžadujte, aby před závazkem sdělili, které moduly jsou validované.

## Příklady

**Startup.** Malý tým stavějící aplikaci na sledování zdraví se zcela opírá o prověřené výchozí hodnoty. TLS ukončují s automaticky obnovovanými certifikáty, u spravované databáze a objektového úložiště zapnou šifrování v klidu s KMS poskytovatele a hesla hashují pomalou solenou funkcí ze standardní knihovny. Místo psaní vlastní kryptografie používají vysokoúrovňové volání autentizovaného šifrování pro to jediné pole, které musejí šifrovat v aplikaci. Tajemství žijí ve správci tajemství platformy, nikdy v repozitáři. Stojí to pár odpolední a odstraňuje celou kategorii katastrofických chyb.

**Podnik.** Globální banka provozuje centralizované KMS a flotilu HSM s kryptografickým inventářem, který sleduje každý klíč a certifikát napříč tisíci službami. Obálkové šifrování chrání zákaznická data, s datovými klíči zabalenými hlavními klíči, které rotují podle plánu, zatímco data zůstávají na místě. Vydávání a obnova certifikátů jsou plně automatizované poté, co je veřejně viditelný výpadek naučil cenu jediného vypršelého certifikátu. Správci klíčů jsou samostatný tým od aplikačních inženýrů, takže péče vynucuje oddělení povinností, a vrstva kryptografické agility jim umožňuje začít pilotovat postkvantové algoritmy pro dlouhodobé archivy.

**Státní správa.** Národní úřad nakládající s utajovanými záznamy používá jen kryptografické moduly validované podle FIPS 140 a u systémů nejvyšší klasifikace se řídí pokyny NSA CNSA. Klíče se generují a drží v HSM, které nikdy nevydají čitelný klíčový materiál, a péče je vázána na klasifikaci dat, takže nejcitlivější klíče drží prověřený personál pod přísným oddělením povinností. Certifikáty běží na spravované vnitřní PKI s automatizovanými životními cykly a průběžné důkazy validované kryptografie napájejí probíhající autorizaci úřadu. Zdokumentovaný postkvantový migrační plán chrání záznamy, které musejí zůstat důvěrné desítky let.

## Obchodní zdůvodnění: motivace, ROI a TCO

Kryptografie je další oblastí, kde skromná investice brání katastrofickým ztrátám hodným titulků. Celkové náklady vlastnictví zahrnují KMS nebo HSM, nástroje správy tajemství a certifikátů a inženýrský čas na návrh životních cyklů a udržování inventáře aktuálního. Tyto náklady jsou skutečné, ale ohraničené. Cena jejich vynechání je únik nezašifrovaných dat, vícehodinový výpadek kvůli vypršelému certifikátu nebo nenávratná ztráta dat kvůli špatně spravovanému klíči, každé s regulačními pokutami, náklady na oznámení a trvalou újmou pověsti.

Nejsilnější návratnost pochází z automatizace a opakovaného použití. Automatizované životní cykly certifikátů odstraňují nejčastější vlastnoručně způsobený výpadek. Centralizovaná správa klíčů s rozumnými výchozími hodnotami znamená, že každá nová služba zdědí šifrování při přenosu i v klidu bez práce týmů, a kryptografie se z opakované daně změní v platformovou schopnost. U regulované a státní práce validované moduly a automatizované důkazy také snižují náklady auditů a autorizace. Při přesvědčování vedení to řekněte prostě: algoritmy jsou zdarma a prověřené, riziko žije ve správě klíčů a provozu certifikátů a malá automatizovaná investice tam brání drahým selháním.

## Antivzory a úskalí

- **Vlastní kryptografie.** Vlastní algoritmy nebo ručně stavěné protokoly, které selhávají jemnými způsoby, jež odhalí jen odborníci.
- **Natvrdo zapsané klíče a tajemství.** Údaje vložené do zdrojového kódu, konfigurace nebo chatu, kde uniknou a nedají se rotovat.
- **Šifrování bez disciplíny klíčů.** Zapnuté šifrování, ale přístup ke klíčům dokořán nebo žádná rotace.
- **Záměna hashování a šifrování.** Brát hash jako vratný nebo ukládat hesla rychlým hashem místo pomalého a soleného.
- **Certifikátová ruleta.** Žádný inventář, žádné sledování expirací a periodické překvapivé výpadky, když certifikát vyprší.
- **Sloučená péče o klíče a přístup k datům.** Jediná identita, která může klíč spravovat i číst data, která chrání.
- **Žádný plán rotace.** Klíče nikdy nerotované, které pod tlakem rychle rotovat nelze.
- **Kryptografie bez agility.** Algoritmy zadrátované tak hluboko, že jejich výměna vyžaduje přepis a blokuje jakoukoli budoucí migraci.
- **Ignorování mandátů validace.** Silné algoritmy v nevalidovaných modulech tam, kde je vyžadována FIPS nebo obdobná validace.

## Model zralosti

- **Úroveň 1, zahájení:** Šifrování je nekonzistentní a často chybí, uplatňuje se reaktivně, když si někdo všimne mezery. Klíče a tajemství jsou zapsané natvrdo nebo se sdílejí neformálně chatem a konfiguračními soubory. Neexistuje inventář ani rotace, certifikáty vyprší překvapivě a týmy občas píšou vlastní kryptografii.
- **Úroveň 2, rozvoj:** TLS a šifrování v klidu jsou zapnuté u hlavních systémů a existuje KMS nebo správce tajemství, ale přijetí je nerovnoměrné a liší se tým od týmu. Některé certifikáty se sledují, jiné ne, rotace je ruční a vzácná a žádný úplný kryptografický inventář to nespojuje.
- **Úroveň 3, standardizace:** Šifrování při přenosu i v klidu je zdokumentovaný výchozí stav vynucovaný v celé organizaci. Klíče žijí v KMS s plánovanou rotací a obálkovým šifrováním, péče o klíče je oddělená od přístupu k datům, životní cykly certifikátů jsou automatizované, vede se kryptografický inventář a tam, kde to regulace vyžaduje, se používají validované moduly.
- **Úroveň 4, řízení:** Kryptografický soubor se měří a řídí proti základním hodnotám. Sledujete předstih před vypršením certifikátů, procento klíčů rotovaných podle plánu, střední dobu odvolání kompromitovaného klíče, počet tajemství nalezených v kódu za období a pokrytí inventářem a tyto metriky porovnáváte s cíli. Rotace a odvolání se nacvičují v pravidelném rytmu se zaznamenanými časy a odchylky spouštějí nápravu, místo aby prošly bez povšimnutí.
- **Úroveň 5, orchestrace:** Kryptografie je platformovou schopností, kterou každá služba dědí ve výchozím stavu, a průběžně se zlepšuje a integruje napříč organizací. Rotace a odvolání jsou rychlé a běžně procvičované, HSM chrání klíče s nejvyššími nároky a kryptografická agilita spolu s aktivním postkvantovým migračním plánem udržuje soubor adaptivní, jak se posouvají algoritmy a mandáty. Důkazy souladu vznikají automaticky a napájejí probíhající autorizaci.

## Náměty k diskusi

1. Které systémy ve vašem souboru ospravedlňují klíče spravované zákazníkem nebo HSM vzhledem k provozním nákladům a riziku katastrofické ztráty?
2. Jak byste vybudovali a udržovali jediný zdroj pravdy pro každý klíč a certifikát, který vlastníte?
3. Jaká je dnes vaše realistická doba rotace kompromitovaného klíče a co ji zpomaluje?
4. Kde vaše architektura ztěžuje výměnu kryptografického algoritmu a jak to napravit před vynucenou migrací?
5. Která z vašich dlouhodobých tajemství by byla důležitá, kdyby je protivník nyní posbíral a dešifroval za léta?
6. Ocitají se někdy tajemství a klíče v kódu, konfiguraci nebo logách a jak byste to poznali?

## Hlavní poznatky

- **Nevymýšlejte vlastní kryptografii.** Používejte prověřené knihovny a standardní algoritmy na nejvyšší bezpečné úrovni abstrakce.
- **Algoritmy jsou snadné; správa klíčů je těžká.** V životním cyklu klíče (generování, distribuce, rotace, odvolání, zničení) žijí skutečná selhání.
- **Vězte o zárukách:** symetrické šifrování a šifrování s veřejným klíčem chrání důvěrnost, podpisy prokazují autenticitu a integritu a hashování odhalí manipulaci, ale není šifrováním.
- **Šifrujte při přenosu aktuálním TLS a v klidu obálkovým šifrováním**, jako výchozí stav každého systému.
- **Oddělte péči o klíče od přístupu k datům**, pro klíče použijte KMS a pro přihlašovací údaje správce tajemství a nikdy ani jedno nezapisujte natvrdo.
- **Automatizujte životní cykly certifikátů**, abyste ukončili výpadky z překvapivého vypršení, a veďte kryptografický inventář.
- **Stavějte na kryptografické agilitě** a pro dlouhodobá tajemství zahajte plán postkvantové migrace.
- **Upřednostňujte validované implementace** (FIPS 140 a platné národní pokyny) tam, kde je vyžaduje regulace nebo klasifikace.

## Reference a další četba

- National Institute of Standards and Technology, *FIPS 140-3: Security Requirements for Cryptographic Modules*.
- National Institute of Standards and Technology, *SP 800-57: Recommendation for Key Management*.
- National Institute of Standards and Technology, *SP 800-131A: Transitioning the Use of Cryptographic Algorithms and Key Lengths*.
- National Institute of Standards and Technology, post-quantum cryptography standards (FIPS 203, 204, and 205).
- Niels Ferguson, Bruce Schneier, and Tadayoshi Kohno, *Cryptography Engineering*.
- Jean-Philippe Aumasson, *Serious Cryptography*.
- David Wong, *Real-World Cryptography*.
- Internet Engineering Task Force, *RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3*.
- Open Web Application Security Project, *Cryptographic Storage Cheat Sheet* and *Transport Layer Protection Cheat Sheet*.
- National Security Agency, *Commercial National Security Algorithm (CNSA) Suite* guidance.
