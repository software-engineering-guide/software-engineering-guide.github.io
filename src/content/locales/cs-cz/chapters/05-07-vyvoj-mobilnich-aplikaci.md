# 5.7 Vývoj mobilních aplikací

## Přehled a motivace

[Vývoj mobilních aplikací](https://en.wikipedia.org/wiki/Mobile_app_development) je disciplína stavby softwaru pro telefony a tablety. Pro mnoho lidí je dnes telefon hlavním nebo jediným počítačem, který vlastní. Mobilní aplikace je tak vstupními dveřmi k vaší službě a často plochou, na níž uživatelé posuzují celou organizaci.

Mobil je samostatné inženýrské prostředí, ne malá verze webu nebo desktopu. Zařízení běží v kapse, na baterii, přes připojení, která přicházejí a odcházejí. Obrazovky jsou malé. Operační systém určuje, co smí aplikace dělat. Existují dvě dominantní platformy ([iOS](https://en.wikipedia.org/wiki/IOS) od Applu a [Android](https://en.wikipedia.org/wiki/Android_%28operating_system%29) od Googlu), každá s vlastními jazyky, pravidly návrhu a obchodem. Aktualizaci nemůžete prostě dodat, kdykoli se vám zachce, protože ji nejprve reviduje obchod a uživatelé si vybírají, kdy ji nainstalují. Tato kapitola staví na frontendovém inženýrství (kapitola 5.6), základech UX (kapitola 5.1) a přístupnosti (kapitola 5.3) a opírá se o aplikační bezpečnost (kapitola 4.2) a CI/CD a dodávání (kapitola 8.1).

Význam pro podnik a stát je velký. Podniky dodávají zákaznické aplikace i interní aplikace pro vlastní zaměstnance, často spravované přes [správu mobilních zařízení](https://en.wikipedia.org/wiki/Mobile_device_management) (MDM: centrální software, který konfiguruje a zabezpečuje firemní zařízení). Vlády staví aplikace pro občany k dávkám, zdraví, identitě a platbám a musejí sloužit všem, včetně lidí na starých zařízeních a pomalých připojeních, podle zákonů o přístupnosti. V obou prostředích je mobil vážným, dlouhodobým závazkem, proto s ním zacházejte se stejnou přísností jako s jakýmkoli jiným produkčním systémem.

## Klíčové zásady

- Navrhujte pro zařízení: malou obrazovku, baterii a síť, která přichází a odchází.
- Předpokládejte přerušované připojení; pracujte nejprve offline a synchronizujte, když to jde.
- Respektujte konvence návrhu a interakce každé platformy.
- Načasování vydání neovládáte; ovládá ho obchod a uživatel.
- Fragmentace je normální; podporujte skutečný rozsah zařízení a verzí OS.
- Data na zařízení ukládejte bezpečně, protože zařízení se ztrácejí a kradou.
- Přístupnost je požadavek, ne závěrečný dotek.
- Přístup ke stavbě volte na celý život aplikace, ne jen na den spuštění.

## Doporučení

### Přístup ke stavbě volte záměrně

Existují tři široké přístupy a každý se hodí pro jiné potřeby.

[Nativní vývoj](https://en.wikipedia.org/wiki/Mobile_app_development) znamená psát zvlášť pro každou platformu jejími nástroji: Swift pro iOS, Kotlin pro Android. Dostanete nejlepší výkon, nejplnější přístup k funkcím zařízení a nejvěrnější pocit platformy za cenu stavby a údržby dvou kódových bází.

[Multiplatformní frameworky](https://en.wikipedia.org/wiki/Cross-platform_software) umožní jedné kódové bázi mířit na obě platformy. [React Native](https://en.wikipedia.org/wiki/React_Native) používá JavaScript a vykresluje skutečné nativní komponenty. [Flutter](https://en.wikipedia.org/wiki/Flutter_%28software%29) používá jazyk Dart a kreslí vlastní widgety. Snižují zdvojené úsilí a mohou urychlit dodávání, ale přidávají závislost na zdraví frameworku a mohou zaostávat za nejnovějšími funkcemi platformy.

[Progresivní webová aplikace](https://en.wikipedia.org/wiki/Progressive_web_app) (PWA: web, který lze nainstalovat a který umí fungovat offline) nepotřebuje obchod a aktualizuje se okamžitě, ale má omezený přístup k některým funkcím zařízení a slabší přítomnost na domovské obrazovce.

Vybírejte podle požadovaných funkcí zařízení, profilu výkonu, horizontu údržby, dovedností, které umíte najmout, a potřebného dosahu. Vysoce výkonná spotřebitelská aplikace může nativní ospravedlnit. Aplikace s obsahem a formuláři s malým týmem se může dobře hodit pro multiplatformní řešení nebo PWA.

### Řiďte se pokyny k návrhu platformy

Každá platforma má zveřejněné, podrobné konvence. Apple poskytuje [Human Interface Guidelines](https://en.wikipedia.org/wiki/Human_interface_guidelines) a Google [Material Design](https://en.wikipedia.org/wiki/Material_Design). Pokrývají navigaci, gesta, typografii, mezery a systémové chování. Dodržování dělá aplikaci povědomou, což snižuje úsilí, které uživatelé vynakládají na učení. Boj proti nim dělá aplikaci cizí a nepohodlnou. Multiplatformní kódová báze musí tam, kde se liší, ctít konvence jednotlivých platforem, ne vnucovat vzhled jedné té druhé.

### Navrhujte pro omezení mobilu

Stavte offline-first: jádrové úkoly nechte fungovat bez připojení, změny ukládejte místně a synchronizujte, když se síť vrátí. Konflikty, když se tatáž data změní na dvou místech, řešte promyšleně. Šetřete baterii a data: seskupujte síťová volání, vyhýbejte se neustálému zjišťování polohy či práci na pozadí, komprimujte přenášená data a respektujte nastavení spořiče dat. Počítejte s fragmentací, širokým rozptylem velikostí obrazovek, výkonu zařízení a verzí OS. Rozsah podpory zvolte na základě skutečných dat o používání a testujte na skromném hardwaru, ne jen na vlajkových lodích. Navrhujte pro malé obrazovky s jasnou hierarchií, velkými dotykovými cíli a obsahem, který se přizpůsobuje různým velikostem a orientacím.

### Plánujte distribuci, verzování a aktualizace

Publikování jde přes [Apple App Store](https://en.wikipedia.org/wiki/App_Store_%28Apple%29) a [Google Play](https://en.wikipedia.org/wiki/Google_Play), každý s procesy revize a politikami, které mohou vydání zdržet nebo zamítnout. Čas revize započítejte do harmonogramu a politiky si přečtěte včas. Protože uživatelé si volí, kdy aktualizovat, budete v terénu vždy mít mnoho verzí zároveň. Udržujte aplikaci zpětně kompatibilní se staršími klienty a verzujte API (kapitola 2.3), aby stará aplikace dál fungovala. Zajistěte cestu, jak aktualizaci vyžadovat, když musíte, například výzvu k vynucené aktualizaci, když je verze nebezpečná nebo nepodporovaná, a používejte ji zřídka. Podniky mohou interní aplikace distribuovat také přes MDM nebo soukromé kanály místo veřejných obchodů.

### Push oznámení a hluboké odkazy používejte opatrně

[Push oznámení](https://en.wikipedia.org/wiki/Push_technology) umožňují oslovit uživatele, když je aplikace zavřená. Používejte je pro skutečnou hodnotu, respektujte souhlas uživatele a oprávnění platformy a vyhněte se šumu, protože lidé vypínají oznámení aplikacím, které přestřelují. [Hluboké odkazy](https://en.wikipedia.org/wiki/Deep_linking) posílají uživatele z odkazu či oznámení přímo na konkrétní obrazovku. Nastavte je tak, aby odkaz otevřel správné místo v aplikaci a ladně spadl na web, když aplikace není nainstalovaná.

### Zabezpečte aplikaci i její data

Zařízení berte jako nedůvěryhodné a možná ztracené. Citlivá data ukládejte do bezpečného úložiště platformy ([iOS Keychain](https://en.wikipedia.org/wiki/Keychain_%28software%29) nebo Android Keystore), nikdy do prostých souborů. Nabídněte [biometrickou autentizaci](https://en.wikipedia.org/wiki/Biometrics) (otisk prstu nebo obličej) k odemčení citlivých akcí, zálohovanou kódem. U spojení s vysokou hodnotou zvažte [připnutí certifikátu](https://en.wikipedia.org/wiki/Public_key_pinning) (kontrolu, že server předloží očekávaný certifikát) a naplánujte rotaci těchto certifikátů. Minimalizujte, co na zařízení ukládáte, chraňte tajemství a řiďte se širšími pokyny v aplikační bezpečnosti (kapitola 4.2).

### Postavte skutečnou testovací a dodávací pipeline

Testujte na skutečných zařízeních, nejen na [emulátorech](https://en.wikipedia.org/wiki/Emulator) a simulátorech, protože hardware, senzory i výkon se liší. K pokrytí reprezentativního spektra modelů a verzí OS použijte laboratoř zařízení nebo cloudovou farmu zařízení. Sestavení, testy, podepisování a odeslání do obchodů automatizujte přes [průběžnou integraci a dodávání](https://en.wikipedia.org/wiki/CI/CD) (kapitola 8.1), včetně beta distribuce testerům před veřejným vydáním. Bezpečná správa podpisových klíčů a přihlašovacích údajů do obchodu je součástí této pipeline.

### Udělejte z přístupnosti požadavek

Podporujte funkce přístupnosti každé platformy: čtečky obrazovky ([VoiceOver](https://en.wikipedia.org/wiki/VoiceOver) v iOS, [TalkBack](https://en.wikipedia.org/wiki/Google_TalkBack) v Androidu), dynamickou velikost textu, dostatečný barevný kontrast a velké dotykové cíle. Ovládací prvky opatřujte popisky, aby je asistivní technologie dokázaly popsat. Testujte skutečnými asistivními nástroji, ne jen automatickými kontrolami. Pro stát je přístupnost zákonný mandát a podrobnosti jsou v kapitole o přístupnosti (5.3).

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| Nativní (Swift, Kotlin) | Nejlepší výkon, plný přístup k zařízení, skutečný pocit platformy | Dvě kódové báze, vyšší náklady, více lidí |
| React Native | Jedna kódová báze v JavaScriptu, skutečné nativní komponenty, rychlé iterace | Závislost na frameworku, složitost propojení, zpoždění funkcí |
| Flutter | Jedna kódová báze, konzistentní UI, silný výkon | Méně běžné dovednosti v Dartu, větší velikost aplikace, vlastní model widgetů |
| Progresivní webová aplikace | Bez obchodu, okamžité aktualizace, jedna webová kódová báze | Omezené funkce zařízení, slabší přítomnost, limity platforem |
| Vynucené aktualizace | Rychle odstraní nebezpečné staré verze | Při nadužívání otravují; mohou zablokovat přístup |
| Připnutí certifikátu | Silná ochrana proti odposlechu | Rozbije se, když certifikáty rotují bez aktualizace aplikace |

Opakujícím se kompromisem je dosah a rychlost dodávání versus hloubka a věrnost. Nativní dává nejbohatší, nejvěrnější zážitek, ale stojí nejvíc na stavbu i údržbu. Multiplatformní přístupy a PWA šetří úsilí a rozšiřují dosah za určitou cenu v pocitu platformy nebo přístupu k zařízení. Pro malý tým dodávající formuláře a obsah bývá sdílení kódové báze moudré. U náročné spotřebitelské aplikace může nativní hloubka cenu ospravedlnit. Rozhodujte se s ohledem na celý život aplikace, ne jen na spuštění.

## Otázky k diskusi s týmem

1. **Jak dlouho podporujeme staré klienty v terénu a je naše API verzované tak, aby dál fungovaly?** Protože uživatelé si volí, kdy aktualizovat, máte vždy nainstalováno mnoho verzí aplikace zároveň a změna backendu, která předpokládá, že jsou všichni aktuální, rozbije dlouhý ocas starších klientů. Rozhodněte o okně zpětné kompatibility, verzujte API, aby stará aplikace dál fungovala, a mějte zřídka používanou cestu vynucené aktualizace pro verze skutečně nebezpečné. Na tom záleží stejně u aplikací státu pro občany i u podnikových aplikací pro zaměstnance, kde lidé na starých zařízeních nemohou nebo nechtějí upgradovat podle vašeho plánu. Přineste současné rozložení verzí a ptejte se, co se rozbije u nejstaršího klienta, který se ještě skutečně používá. Pokud toto rozložení neznáte, instrumentujte ho, než dodáte další rozbíjející změnu.

2. **Jaký je náš práh pro poslání push oznámení a kdo rozhoduje, co stojí za vyrušení uživatele?** Push oznámení zastihnou lidi, když je aplikace zavřená, což je dělá mocnými a snadno zneužitelnými, a uživatelé vypínají oznámení (nebo mažou aplikaci) u produktů, které přestřelují. Dohodněte se, co je skutečná hodnota, jak uživatelé řídí frekvenci a kanál a jak ctíte souhlas platformy místo otravného dožadování oprávnění. Bez sdíleného prahu sáhne každý tým s metrikou po pushi a celý kanál se promění v šum. Přineste oznámení odeslaná za poslední měsíc a ptejte se, za která by vám uživatel poděkoval. Byla-li většina propagační, zpřísněte politiku dřív, než to za vás udělá míra odhlašování.

3. **Je naše mobilní dodávací pipeline skutečná a pokrývá podepisování, farmu zařízení a beta distribuci, nebo je vydání stresující ruční shon?** Mobil přidává nástrahy, které web nemá: revize obchodu může vydání zdržet nebo zamítnout, s podpisovými klíči a přihlašovacími údaji se musí zacházet bezpečně a hardware a senzory se liší natolik, že emulátory skryjí skutečné problémy. Automatizace sestavení, testů, podepisování a odeslání přes CI/CD s beta distribucí testerům a cloudovou farmou zařízení pokrývající modely, které uživatelé skutečně nosí, mění vydání z hrdinství v rutinu. Rozhodněte, kdo vlastní pipeline a podpisové klíče a jak se čas revize obchodu zabuduje do každého plánu vydání. Přineste příběh posledního vydání a spočítejte ruční kroky. Každý je místem, kde se pod termínem může stresující vydání pokazit.

4. **Zvolili jsme nativní, multiplatformní nebo progresivní webovou aplikaci na celý život produktu, nebo jen na den spuštění?** Přístup ke stavbě je na roky jedinou největší pákou nákladů i schopností mobilní aplikace a volba učiněná kvůli rychlému dodání vás může uvěznit: nativní koupí nejbohatší přístup k zařízení a pocit platformy za cenu dvou kódových bází a dvou sad dovedností, zatímco multiplatformní a PWA sdílejí kód, ale přidávají závislost na frameworku nebo přicházejí o přístup k některým funkcím. U velkého týmu toto rozhodnutí řídí nábor, rozpočet údržby a to, jak rychle umíte přijmout každé roční vydání OS, takže si zaslouží výslovného vlastníka, ne výchozí volbu od autora prvního prototypu. Přineste požadované funkce zařízení, profil výkonu, horizont údržby a dovednosti, které skutečně umíte najmout, a upřímně řekněte, o které funkce platformy byste v každé variantě přišli. V podnikovém a státním prostředí zvažte, zda je aplikace dlouhodobým závazkem, který musí přežít fluktuaci zaměstnanců a desetiletí změn platforem, a rozhodnutí i jeho zdůvodnění zaznamenejte, aby budoucí tým nemusel hádat, proč kódová báze vypadá tak, jak vypadá.

5. **Jaký rozsah podpory zařízení a verzí OS naši skuteční uživatelé potřebují a testujeme na hardwaru, který skutečně nosí, místo na telefonech na našich stolech?** Fragmentace je normálním stavem mobilu: uživatelé pokrývají široký rozptyl velikostí obrazovek, výkonu zařízení a verzí OS a aplikace vyladěná na vlajkových lodích týmu poběží líně nebo rozbitě na skromném hardwaru, který velká část publika vlastní. Stanovit rozsah podpory je kompromis mezi dosahem a úsilím, protože každý starší model a verze OS, který slíbíte podporovat, rozšiřuje testovací matici i zátěž údržby, takže rozsah musí vycházet ze skutečných dat o používání, ne z předpokladu. Přineste rozložení zařízení a verzí OS, modely, které cloudová farma či laboratoř dnes pokrývá, a výkon změřený na slabém hardwaru, ne jen v simulátorech. U aplikací státu pro občany je to téměř nevyjednatelné, protože musíte sloužit všem, včetně lidí se starými zařízeními a pomalými připojeními, a podle povinností přístupnosti, a u podnikových flotil byste měli testovat přesné odolné telefony, které zaměstnanci nosí, ne obecný vzorek.

6. **Jaká citlivá data žijí na zařízení a je každý jejich kus chráněn před telefonem, který je ztracený, ukradený nebo v cizích rukou?** Mobilní zařízení cestuje v kapse a ztrácí se či krade, takže jakákoli data nebo tajemství v prostém souboru dělí od vystavení jediný zatoulaný telefon a dosah škody roste s každým uživatelem. Hlediska se táhnou proti sobě: cachování dat na zařízení je to, co umožňuje offline-first a drží aplikaci rychlou, přesto je každá cachovaná položka závazkem, který musí ležet v bezpečném úložišti platformy (iOS Keychain nebo Android Keystore), musí být minimalizován a ideálně chráněn biometrií nebo kódem. Přineste inventář toho, co přesně aplikace ukládá místně, kde je každá položka uložena, co ji odemyká a zda spojení s vysokou hodnotou používají připnutí certifikátu s proveditelným plánem rotace. V podnikovém prostředí to navažte na politiku správy mobilních zařízení a vzdálené vymazání a ve státním berte osobní data na zařízení jako expozici soukromí a právní, kterou je nutné ospravedlnit, zdokumentovat a obhájit při auditu.

## Pohled podle sektoru

**Startup.** S drobným týmem a malou rezervou si zřídka můžete dovolit dvě nativní kódové báze nebo dvě sady dovedností, takže obvykle vyhrává multiplatformní framework nebo i PWA, která z jedné kódové báze dosáhne na oba obchody. Jeden jádrový úkol, na kterém záleží, dodejte offline-first, token držte v bezpečném úložišti, ne v prostém souboru, a čas revize obchodu započítejte do každého vydání, aby zamítnutí nezbouralo datum spuštění. Vynucené aktualizace, připnutí certifikátu a farmu zařízení vynechte, dokud je skutečné používání neospravedlní.

**Malá firma.** Bez vyhrazeného mobilního specialisty a s napjatým rozpočtem se silně přikloňte ke koupi před stavbou: nástroj pro tvorbu aplikací bez kódu, aplikace pod vlastní značkou od dodavatele pokladního nebo rezervačního systému nebo dobře udělaná PWA z vašeho stávajícího webu často překoná zakázkovou aplikaci, kterou neudržíte. Objednáte-li aplikaci, podpisové klíče a účty v obchodě vlastněte sami, aby dodavatel nemohl vaši přítomnost držet jako rukojmí, a ve smlouvě trvejte na přístupnosti a bezpečném ukládání na zařízení. Rozsah držte u jednoho či dvou úkolů, které zákazníci na telefonu skutečně dělají.

**Podnik.** V měřítku je aplikace dlouhodobým závazkem napříč mnoha týmy, proto standardizujte přístup ke stavbě, vzor bezpečného úložiště, pipeline CI/CD a politiku verzování API, místo aby je každý produkt vymýšlel znovu. Interní aplikace pro zaměstnance obvykle jdou přes správu mobilních zařízení kvůli instalaci, konfiguraci, vzdálenému vymazání a politice, zatímco zákaznické aplikace potřebují farmu zařízení pokrývající skutečné používání a auditovanou přístupnost a bezpečnost. Podpisové klíče, přihlašovací údaje do obchodů a načasování vydání řiďte centrálně, aby rozbíjející změna backendu nikdy neodřízla dlouhý ocas starších klientů.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí každou volbu. Musíte sloužit všem, včetně lidí se starými zařízeními a pomalými připojeními, takže přístupnost je zákonný mandát ověřovaný skutečnými asistivními nástroji a široký rozsah podporovaných zařízení je téměř nevyjednatelný. Upřednostňujte přístupy a smlouvy, které se vyhnou závislosti na dodavateli, udržují data přenositelná a umožní veřejnosti vidět, co aplikace s jejich daty dělá, a s osobními daty na zařízení zacházejte jako s expozicí, kterou musíte ospravedlnit a zdokumentovat při auditu.

## Příklady

**Startup.** Tříčlenný startup stavějící aplikaci na sledování návyků musel dosáhnout na iOS i Android, ale nemohl si dovolit dvě nativní kódové báze ani dvě sady dovedností. Zvolili multiplatformní framework, aby jeden malý tým mohl dodávat do obou obchodů, a od začátku navrhovali offline-first, takže uživatel mohl zapsat návyk v metru bez signálu a synchronizovat později. Přihlašovací token drželi v bezpečném úložišti platformy místo v prostém souboru, čas revize obchodu zabudovali do každého plánu vydání a vedle vlastních telefonů testovali na pár levných starších, což zachytilo líný výkon, který by jinak dodali.

**Podnik.** Logistická firma postavila interní aplikaci pro řidiče a skladníky. Protože sklady a rozvozové trasy mají výpadkový signál, tým zvolil návrh offline-first: skenování a aktualizace stavu se ukládají místně a synchronizují po obnovení připojení. Použili multiplatformní framework, aby malý tým obsloužil obě platformy z jedné kódové báze. Aplikace se distribuuje přes správu mobilních zařízení místo veřejných obchodů, takže IT řídí instalaci, konfiguraci a bezpečnostní politiku na firemních zařízeních. Citlivé přihlašovací údaje žijí v bezpečném úložišti platformy a aplikaci odemyká biometrie. Cloudová farma zařízení testuje reprezentativní spektrum odolných telefonů, které zaměstnanci skutečně nosí.

**Státní správa.** Národní úřad dodal aplikaci pro občany k identitě a dávkám. Přístupnost byla od prvního dne tvrdým požadavkem: plná podpora čteček obrazovky, dynamická velikost textu a silný kontrast, testované skutečnými asistivními nástroji v souladu se zákonem. Protože občané používají obrovský rozsah zařízení, tým podporoval široké pásmo starších modelů a pomalých připojení a jádrové úkoly nechal fungovat offline. Citlivá data zůstávají v bezpečném úložišti zařízení, přístup chrání biometrie a spojení s vysokou hodnotou používají připnutí certifikátu s naplánovaným procesem rotace. Verzování API udržuje starší nainstalované aplikace funkční a pro bezpečnostní opravy existuje zřídka používaná cesta vynucené aktualizace. Termíny revize obchodu jsou zabudované do každého plánu vydání.

## Obchodní zdůvodnění: motivace, ROI a TCO

Mobil je místem, kde se mnoho uživatelů setkává s vaší službou, takže aplikace ovlivňuje přijetí, spokojenost i dokončování úkolů, na nichž organizaci záleží. Rychlá, spolehlivá, dobře navržená aplikace zvyšuje používání a snižuje zátěž podpory. Podniku může interní mobilní aplikace měřitelně zvýšit produktivitu mobilní pracovní síly a omezit papírování. Vládě použitelná aplikace pro občany rozšiřuje přístup a snižuje poptávku po call centrech a osobní obsluze.

Z hlediska celkových nákladů vlastnictví (TCO) je volba přístupu největší pákou. Nativní znamená platit za dvě kódové báze a dvě sady dovedností po celý život aplikace. Multiplatformní část toho vymění za závislost, kterou musíte udržovat aktuální. Nad rámec kódu rozpočtujte poplatky obchodům a revizní cykly, testovací laboratoř či cloudovou farmu, průběžnou podporu verzí OS, jak platformy vydávají každý rok, a bezpečnostní práci, kterou mobil vyžaduje. Cena nedostatečných investic se projeví pády na nepodporovaných zařízeních, bezpečnostními incidenty z nechráněných dat na zařízení, zamítnutými nebo zdrženými vydáními a uživateli, kteří opustí pomalou či nepohodlnou aplikaci.

Při přesvědčování vedení spojte aplikaci s konkrétními výsledky: dokončováním úkolů, udržením, produktivitou pracovní síly nebo sníženými náklady podpory. Oceňte celé rozhodnutí o přístupu za život aplikace, ne jen první vydání, a pojmenujte rizika (bezpečnost, zákon o přístupnosti, zamítnutí obchodem), která vážná mobilní praxe snižuje.

## Antivzory a úskalí

- **Mobil jako zmenšený web:** ignorování dotyku, gest a konvencí platforem.
- **Předpoklad dokonalé sítě:** žádné zacházení s offline, takže se aplikace rozbije, jakmile spadne signál.
- **Testování jen na nejnovější vlajkové lodi:** skrývá špatný výkon na zařízeních, která skuteční uživatelé nosí.
- **Tajemství v prostých souborech:** citlivá data vystavená, když se zařízení ztratí nebo ukradne.
- **Přemíra oznámení:** příliš mnoho pushů, takže uživatelé aplikaci ztlumí nebo smažou.
- **Ignorování času revize obchodu:** plány vydání předpokládající okamžité publikování a pak skluz.
- **Žádná cesta vynucené aktualizace:** nebezpečné staré verze žijí dál bez možnosti je vyřadit.
- **Vysávání baterie a dat:** neustálá práce na pozadí a upovídaná síť, které uživatelé zaznamenají.
- **Přístupnost jako dodatečný nápad:** vylučuje uživatele a u státu porušuje zákon.
- **Jedna kódová báze nucená vypadat všude stejně:** aplikace, která na obou platformách působí cize.

## Model zralosti

**Úroveň 1: Zahájení.** Mobil je ad hoc a reaktivní. Aplikace se staví jako web, testuje se na vlastních telefonech týmu a často se offline rozbije. Na bezpečné úložiště, přístupnost a termíny revize obchodu se moc nemyslí. Vydání jsou stresující ruční shon a přístup ke stavbě ani podpisové klíče nikdo nevlastní.

**Úroveň 2: Rozvoj.** Objevují se základní postupy, ale jsou mezi týmy a produkty nekonzistentní. Pro danou aplikaci se zvolí přístup ke stavbě, řídí se základy platformy, testuje se na pár skutečných zařízeních a existuje nějaké zacházení s offline a bezpečné úložiště. Sestavení jsou zčásti automatizovaná a někdo vlastní odeslání do obchodů, přesto může aplikace jiného týmu vše dělat jinak nebo vůbec.

**Úroveň 3: Standardizace.** Dobrá praxe je zdokumentovaná a vynucovaná v celé organizaci. Offline-first je výchozí, zdokumentovaný rozsah podporovaných zařízení se testuje v laboratoři nebo cloudové farmě a pokyny návrhu platforem a přístupnost se dodržují a ověřují skutečnými asistivními nástroji. Bezpečné úložiště, biometrie a verzování API jsou standardem, CI/CD automatizuje sestavení, testy, podepisování a beta distribuci a čas revize obchodu se plánuje do každého vydání.

**Úroveň 4: Řízení.** Kvalita mobilu se měří a řídí proti základním hodnotám. Pády, výkon studeného startu a vykreslování obrazovek, spotřeba baterie a dat a míry dokončení úkolů se průběžně zachycují ze skutečných zařízení a sledují proti cílům, s rozpadem po modelech a verzích OS, takže regrese na slabém hardwaru se zachytí, ne dodá. Přístupnost a bezpečnost se auditují, ne předpokládají, sledují se míry odhlašování oznámení a přijetí aktualizací a na základě těchto důkazů se reviduje rozsah podpory i přístup ke stavbě. Rozhodnutí vydání zastavit nebo opravit stojí na metrikách, ne na tom, jak aplikace působila na telefonu vedoucího.

**Úroveň 5: Orchestrace.** Mobil se průběžně zlepšuje a integruje napříč organizací a přizpůsobuje se, jak se posouvá krajina zařízení. Rotace certifikátů, cesty vynucené aktualizace a rollback jsou rutina, rozsah podpory a přístup ke stavbě se přehodnocují na důkazech, jak platformy vydávají každý rok, a celé spektrum uživatelů a zařízení se bere jako prvotřídní. Plánování mobilu je propojené s bezpečností, přístupností, API a dodávací praxí, takže změna OS, nová třída zařízení nebo změna politiky se vstřebá jako rutinní práce, ne jako nouzový stav.

## Náměty k diskusi

- Jak se pro daný produkt rozhodnete mezi nativním, multiplatformním a progresivní webovou aplikací?
- Jaký rozsah podporovaných zařízení a verzí OS odpovídá datům o skutečných uživatelích a jak ho udržet aktuální?
- Kde je offline-first ve vaší aplikaci nezbytný a jak vyřešíte konflikty synchronizace?
- Kdy je vynucená aktualizace oprávněná a jak se vyhnout nespravedlivému blokování uživatelů?
- Jak budete testovat na skutečných zařízeních v měřítku, které odpovídá vašim uživatelům?
- Jaká citlivá data žijí na zařízení a jak je každý kus chráněn?
- Jak ze sdílené kódové báze ctíte konvence jednotlivých platforem?

## Hlavní poznatky

- Přístup ke stavbě (nativní, multiplatformní nebo PWA) volte na celý život aplikace.
- Řiďte se pokyny návrhu platforem, aby aplikace působila povědomě a snižovala námahu uživatele.
- Navrhujte pro omezení mobilu: offline-first, úsporná baterie a data, fragmentace, malé obrazovky.
- Načasování vydání neovládáte; počítejte s revizí obchodu, verzováním a vynucenými aktualizacemi.
- Push oznámení a hluboké odkazy používejte zdrženlivě a se souhlasem.
- Data na zařízení zabezpečte bezpečným úložištěm, biometrií a tam, kde je to opodstatněné, připnutím certifikátu.
- Testujte na skutečných zařízeních a automatizujte mobilní pipeline přes CI/CD.
- Přístupnost udělejte požadavkem, což je pro stát zákonný mandát.

## Reference a další četba

- Apple, *Human Interface Guidelines*
- Google, *Material Design* guidelines
- Apple, *App Store Review Guidelines*
- Google, *Google Play developer policies and Android developer documentation*
- OWASP, *Mobile Application Security Verification Standard (MASVS)* and *Mobile Security Testing Guide*
- React Native project documentation
- Flutter project documentation
- Google, *web.dev* guidance on progressive web apps
- U.S. Section 508 and WCAG (Web Content Accessibility Guidelines) references for mobile accessibility
- NIST, *Guidelines on mobile device security and management*
