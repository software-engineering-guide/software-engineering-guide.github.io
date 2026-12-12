# 10.13 Meziorganizační spolupráce

## Přehled a motivace

Meziorganizační spolupráce je společná práce na softwaru a technologii dvou nebo více nezávislých organizací, které nemají společného vlastníka, rozpočet ani linii velení. Liší se od týmové práce uvnitř firmy (kapitola 1.2). Uvnitř jedné firmy může vedoucí nakonec lidi řídit, rozsuzovat spory a přerozdělovat zdroje. Přes organizační hranice nikdo. Každá strana si ponechává vlastní právní identitu, pobídky a právo odejít, takže spolupráci je třeba *vyslužit a udržovat* správou, smlouvami a důvěrou, ne *nařídit*. Tato kapitola patří do části o řízení, protože meziorganizační práce je v zásadě problém strategie, správy a vztahů s technickými důsledky, ne naopak.

Motivací je, že žádná jediná organizace nedokáže postavit ani ovládat všechno, co stojí za to mít. Základní software, jako operační systémy, kryptografické knihovny, webové protokoly a cloudové nástroje, se dnes staví společně, protože náklady na jeho zdvojování jsou obrovské a hodnota sdíleného interoperabilního základu je větší než jakákoli soukromá výhoda z jeho hromadění. **[Koopetice](https://en.wikipedia.org/wiki/Coopetition)** (směs *kooperace* a *konkurence*, kdy rivalové spolupracují na sdíleném základu a přitom dál soutěží v produktech nad ním) se stala normou. Konkurující firmy společně vyvíjejí tentýž open-source runtime a pak se odlišují službami postavenými nad ním. Kvůli měřítku a síťovým efektům poráží sdílený standard, který může používat každý, proprietární, který můžete používat jen vy.

Pro podniky a státní správu jsou sázky přímé a konkrétní. Podniky vstupují do **[konsorcií](https://en.wikipedia.org/wiki/Consortium)** (skupin financovaných členy a založených za sdíleným účelem) a open-source nadací, aby utvářely platformy, na kterých závisejí, a vyhnuly se uzamčení u jediného dodavatele (kapitoly 10.3, 10.11). Státy tomuto problému čelí neustále. Úřady musejí sdílet data, aby dodaly službu, kterou občan zažívá jako jedinou interakci. Jurisdikce musejí spolupracovat přes hranice. Veřejný sektor stále častěji staví **sdílené platformy**: společné služby, jako identitu, platby nebo oznámení, postavené jednou a znovu používané mnoha úřady. Vzkvétající **GovTech ekosystém** (síť startupů, dodavatelů a veřejných orgánů stavějících technologii pro státní správu) závisí na tom, že právně oddělené organizace v praxi spolupracují.

## Klíčové zásady

- **Nikdo nevelí.** Přes hranice máte vliv, ne pravomoc; navrhujte pro souhlas, ne pro rozkaz.
- **Neutralita umožňuje účast.** Neutrální domov dovolí rivalům přispívat, aniž by předali výhodu konkurentovi.
- **Pobídky slaďte před architekturou.** Spolupráce selhává na nesladěných zájmech mnohem častěji než na technické nekompatibilitě.
- **[Interoperabilita](https://en.wikipedia.org/wiki/Interoperability) je technickým základem.** [Otevřené standardy](https://en.wikipedia.org/wiki/Open_standard) a rozhraní (kapitola 3.8) jsou tím, co nezávislým systémům dovoluje se skutečně propojit.
- **Příspěvky a duševní vlastnictví udělejte výslovnými.** Kdo co vlastní a kdo to smí používat, musí být zapsáno před zahájením práce, ne po ní.
- **Důvěra se buduje po malých ověřitelných krocích.** Začněte úzce, dodávejte a rozsah rozšiřujte, jak se hromadí záznam o plnění.
- **Navrhujte pro odchod.** Kterákoli strana může odejít; spolupráce musí odchody přežít bez zhroucení nebo ovládnutí.

## Doporučení

### Zvolte formu spolupráce, která sedí cíli

Jediný model neexistuje, proto vybírejte záměrně. **Průmyslové aliance a konsorcia** udávají směr a sdružují financování pro určitou oblast. **Open-source nadace** (neutrální neziskové organizace jako [Linux Foundation](https://en.wikipedia.org/wiki/Linux_Foundation) nebo [Apache Software Foundation](https://en.wikipedia.org/wiki/Apache_Software_Foundation), které drží a spravují sdílený kód) hostí software, na kterém mnoho organizací staví a závisí. **[Standardizační orgány](https://en.wikipedia.org/wiki/Standards_organization)** (organizace jako ISO, IETF nebo W3C, které vydávají dohodnuté technické specifikace) vytvářejí pravidla interoperability, podle kterých všichni programují. **[Společné podniky](https://en.wikipedia.org/wiki/Joint_venture)** vytvářejí nový společně vlastněný subjekt pro sdílený obchodní cíl. **[Partnerství veřejného a soukromého sektoru](https://en.wikipedia.org/wiki/Public%E2%80%93private_partnership) (PPP)**, dlouhodobá uspořádání, v nichž stát a soukromé firmy sdílejí dodávku, financování a riziko veřejné služby, spojují veřejný mandát se soukromou schopností. **Meziresortní a mezivládní spolupráce** propojuje veřejné orgány přímo. Sadu nástrojů doplňují **sdílené platformy a sdílené služby**, **dohody o sdílení dat** a koopetice. Formu slaďte s cílem: lehké sladění chce alianci; sdílený kód chce nadaci; trvanlivý obchodní nástroj chce společný podnik.

### Zaveďte neutrální správu přes hranici

Protože žádný účastník nemůže ostatním velet, správa musí být výslovná a ideálně neutrální. Sdílená aktiva (kód, ochranné známky, roadmapy) svěřte **neutrální nadaci**, ne jednomu členovi, aby je žádný účastník nemohl jednostranně uchopit nebo řídit. Jasně definujte **rozhodovací práva**: kdo rozhoduje o technickém směru (často technická řídicí komise), kdo ovládá rozpočet a jak se řeší spory. Zveřejněte **sdílenou roadmapu**, aby strany mohly plánovat proti společnému směru. Přijměte psaný model správy, aby pravomoc plynula z dohodnutých pravidel, ne od nejhlasitějšího či největšího. „Meritokracie“ Apache (vliv získaný příspěvky) a struktury správních rad nadací jsou osvědčené vzory.

### Podmínky příspěvků a duševního vlastnictví vyslovte předem

[Duševní vlastnictví](https://en.wikipedia.org/wiki/Intellectual_property) (**IP**, právně chráněné výtvory jako kód, patenty a ochranné známky) je místem, kde se spolupráce v dobré víře láme nejčastěji. Vyřešte ho dřív, než napíšete kód. Použijte jasnou **[open-source licenci](https://en.wikipedia.org/wiki/Open-source_license)** (kapitola 10.3), aby každý znal svá práva k užití a dalšímu šíření. Vyžadujte **[smlouvu o licenci přispěvatele](https://en.wikipedia.org/wiki/Contributor_License_Agreement) (CLA)** nebo **Developer Certificate of Origin (DCO)**, mechanismy, jimiž přispěvatelé potvrzují, že mají právo svůj kód přispět, a udělují potřebnou licenci, aby sdílené aktivum mělo čistý původ. Výslovně vyřešte patenty, často doložkou o nevymáhání nebo patentovým příslibem, aby přispěvatel později nemohl žalovat uživatele sdíleného díla. Psané podmínky duševního vlastnictví mění vágní dobrou vůli v trvanlivou a vymahatelnou jasnost.

### Pečlivě smluvně ošetřete data, soukromí a antimonopolní právo

Spolupráce nezávislých organizací nese právní riziko, které práce uvnitř firmy nemá. **Dohody o sdílení dat** musejí určit účel, povolené užití, bezpečnostní kontroly, dobu uchování a odpovědnost a respektovat právo na ochranu soukromí a osobních údajů (kapitola 4.5), včetně právního základu pro sdílení osobních údajů a tam, kde se to vyžaduje, smluv o zpracování údajů. **[Antimonopolní právo](https://en.wikipedia.org/wiki/Competition_law)** (právo hospodářské soutěže, které zakazuje dohody nepřiměřeně omezující trh) je živým omezením, kdykoli spolupracují konkurenti. Spolupráci držte u předkonkurenčního základu. Vyhněte se výměně obchodně citlivých informací, jako jsou ceny. Zdokumentujte, že účelem je interoperabilita a sdílená infrastruktura, ne koluze. Právníky zapojte brzy. Přešlap v datech nebo v soutěžním právu může spolupráci zrušit a členy vystavit sankcím.

### Stavějte na interoperabilitě a otevřených standardech

Interoperabilita, schopnost nezávislých systémů vyměňovat si a využívat informace (kapitola 3.8), je technickým základem, který všechno ostatní umožňuje. Upřednostňujte **otevřené standardy** (veřejně dostupné specifikace, které smí implementovat každý bez svolení nebo poplatku) a stabilní zdokumentovaná rozhraní (**API**, [aplikační programovací rozhraní](https://en.wikipedia.org/wiki/API)), aby se strany mohly propojit, aniž by závisely na proprietárních vnitřnostech jednoho dodavatele. Ve státní správě jsou to společné datové standardy a sdílená API, co úřadům dovoluje skládat služby přes hranice (kapitola 7.1). Bez interoperability spolupráce degeneruje do křehkých integrací bod-bod, které upevňují závislost, místo aby umožňovaly sdílenou hodnotu.

### Záměrně pěstujte pobídky a důvěru

Protože je účast dobrovolná, musí každá organizace dál vidět přínos a každá musí ostatním důvěřovat dost na to, aby investovala. Sdílenou hodnotu učiňte viditelnou a zhruba úměrnou příspěvku, aby se žádný velký přispěvatel necítil vykořisťovaný a žádný černý pasažér nedominoval. Začněte s úzkým rozsahem s nízkými sázkami, dodejte něco skutečného a rozšiřujte, jen jak roste záznam o plnění. Je to stejná logika budování důvěry jako u inovačních partnerství (kapitola 10.9) a InnerSource (kapitola 1.2), rozšířená přes hranici firmy. Transparentnost (otevřená rozhodnutí, otevřené roadmapy, otevřené metriky) udržuje důvěru tam, kde to pravomoc neumí.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| **Open-source nadace** | Neutrální domov; sdílené náklady; široké přijetí; žádný jediný vlastník | Pomalejší rozhodování; je třeba financovat a obsadit; režie správy |
| **Konsorcium a průmyslová aliance** | Utváří směr; sdružuje financování; váha odvětví | Může uvíznout v politice; riziko ovládnutí velkými členy |
| **Standardizační orgán** | Trvanlivá interoperabilita; široká legitimita | Velmi pomalé; specifikace mohou zaostávat za praxí; těžký proces |
| **Společný podnik** | Jasné vlastnictví a obchodní nástroj; vyčleněné zdroje | Složité založit i rozpustit; spory o ukončení a duševní vlastnictví |
| **Partnerství veřejného a soukromého sektoru** | Spojuje veřejný mandát se soukromou schopností | Riziko odpovědnosti a uzamčení; dlouhé, tuhé smlouvy |
| **Koopetice** | Sdílený základ, konkurenční odlišení nad ním | Antimonopolní expozice; hranice mezi sdílením a soutěží je křehká |

Určujícím napětím je **sdílená hodnota proti individuální kontrole**. Čím víc strana vloží do neutrálního společného statku, tím větší je kolektivní přínos a tím méně může výsledek jednostranně ovládat. Řešením je záměrně vést čáru. Spolupracujte na předkonkurenčním základu, kde všichni těží ze společné báze. Kontrolu si ponechte tam, kde žije skutečná konkurenční nebo suverénní výhoda (kapitoly 10.11, 3.8).

## Otázky k diskusi s týmem

1. **Jsou naše sdílená aktiva svěřená neutrálnímu domovu, nebo je drží jeden účastník, který je později může forknout, přelicencovat nebo stáhnout?** Přes organizační hranice nikdo nevelí, takže kdo drží kód, ochranné známky a roadmapu, je může nakonec řídit nebo uchopit. Neutrální nadace dovolí rivalům přispívat, aniž by předali výhodu konkurentovi, a přesně proto existují modely Linux Foundation a Apache Software Foundation. Vlastní-li společný statek jediný člen, je každý ostatní od ovládnutí jen jedno rozhodnutí o přelicencování. Přineste každé sdílené aktivum, do kterého přispíváte, a ptejte se, kde právně sídlí a kdo ovládá jeho směr. Zní-li odpověď „náš největší partner“, máte riziko ovládnutí, které je třeba opravit dřív, než investujete další inženýrské úsilí.

2. **Zvolili jsme formu spolupráce záměrně podle cíle, nebo jsme sáhli po tom, co známe?** Lehké sladění chce alianci; sdílený kód chce nadaci; trvanlivá pravidla interoperability chtějí standardizační orgán; vyčleněný obchodní nástroj chce společný podnik; veřejná služba chce partnerství veřejného a soukromého sektoru. Každá nese jiné důsledky pro rychlost, náklady a ukončení a výběr špatné je cestou, jak spolupráce uvíznou v politice nebo zkostnatí v tuhé dlouhodobé smlouvě. Formu slaďte s tím, co skutečně potřebujete, a upřednostněte nejlehčí strukturu, která to dosáhne. Přineste konkrétní výsledek, který od dané spolupráce chcete, a otestujte ho proti možnostem. Vstupujete-li do těžkotonážního konsorcia kvůli něčemu, co by vyřešil sdílený repozitář a psaná poznámka o správě, zmenšete to.

3. **Jak bráníme černému pasažérství a udržujeme příspěvky zhruba úměrné přínosům?** Společný statek chátrá, když strany sdílenou práci spotřebovávají, ale nikdy nepřispívají, a praská, když se velký přispěvatel cítí černými pasažéry vykořisťovaný. Sdílenou hodnotu učiňte viditelnou, příspěvky držte zhruba úměrné přínosům a začněte s úzkým rozsahem s nízkými sázkami, aby se důvěra a záznam o plnění hromadily dřív, než rozšíříte, co sdílíte. Transparentnost (otevřená rozhodnutí, roadmapy a metriky) udržuje spolupráci tam, kde ji nikdo nemá pravomoc vynutit. Přineste poctivý účet toho, co si vaše organizace z každého sdíleného projektu bere a co vrací. Jste-li u něčeho, na čem závisíte, čistým příjemcem, potichu oslabujete právě to, co vás chrání před uzamčením u jediného dodavatele.

4. **Kde je hranice mezi tím, na čem spolupracujeme, a tím, v čem soutěžíme, a kdo je kvalifikovaný ji hlídat?** Koopetice funguje jen tehdy, když se všichni shodnou, že spolupráce končí u předkonkurenčního základu, protože v okamžiku, kdy si konkurenti vymění ceny, roadmapy prozrazující tržní strategii nebo zákaznická data, se spolupráce mění v koluzi a vystavuje každého člena sankcím práva hospodářské soutěže. U velkého týmu je nebezpečím, že inženýři hluboko ve sdíleném repozitáři sklouznou ke sdílení věcí, které by právníci nikdy neschválili, jen proto, že se čára nikdy nevedla. Přineste písemné vyjádření, co spolupráce pokrývá a co výslovně vylučuje, plus antimonopolní zábrany, které přezkoumali vaši právníci, a jmenujte osobu, která přezkoumává nové pracovní skupiny, než vzniknou. V podnikovém a státním prostředí, kde regulátoři pečlivě zkoumají společné podniky a konsorcia, berte zdokumentovanou a právníky schválenou hranici jako podmínku účasti, ne jako papírování, které se doplní po zahájení vyšetřování.

5. **Jaký je náš plán odchodu, když bude spolupráce ovládnuta, uvázne nebo se zhroutí, a chrání nás správa skutečně?** Kterákoli strana může odejít, dominantní člen může společný statek řídit ke svým cílům a konsorcium se může scházet léta, aniž by něco dodalo, takže musíte předem vědět, jak byste odešli a co byste si ponechali. Protilehlým ohledem je, že navrhování pro odchod (přenositelná data, forkovatelný kód pod otevřenou licencí, žádná závislost na jediném dodavateli) stojí úsilí, které působí jako plýtvání, dokud je vztah zdravý. Přineste podmínky licence, to, kde právně sídlí ochranné známky a roadmapa, a konkrétní odpověď, co by vaše organizace udělala v týdnu, kdy klíčový partner odejde. Pro veřejný orgán nesoucí víceletý závazek vůči občanům je platforma, kterou nelze forknout a drží ji jeden člen, rizikem kontinuity služby, na které lidé závisejí, proto před zapojením vyžadujte písemně neutrální úschovu a práva na odchod.

6. **Jak změříme, zda tato spolupráce skutečně přináší hodnotu, a jaké doklady by nás přiměly odejít?** Meziorganizační práce hromadí zombie členství: konsorcia, která dál financujete a obsazujete dlouho poté, co přínos vybledl, protože odchod působí jako politické prohlášení a návratnost nikdo nesleduje. Předem se shodněte, jak vypadá úspěch (náklady ušetřené oproti soukromé stavbě, funkce dodané na sdíleném základu, snížené uzamčení), a stanovte práh, který spustí přezkum vaší účasti. Přineste roční cenu svého místa, hodiny lidí, které vkládáte, a upřímný pohled na to, co jste za poslední rok dostali zpět. V podnikových a státních portfoliích, kde se členství napříč útvary množí a zřídka ruší, jmenujte, kdo každý vztah vlastní, v pevném rytmu ho přezkoumává a má pravomoc odstoupit, protože spolupráce, za jejíž přezkum nikdo neodpovídá, je spolupráce, ze které nikdo nikdy neodejde.

## Pohled podle sektoru

**Startup.** Vaším nejvzácnějším zdrojem je inženýrská pozornost, proto spolupracujte jen proto, abyste přestali znovu vynalézat komoditní závislost, nikdy kvůli prestiži ve standardizační komisi. Společně udržujte jednu sdílenou knihovnu, kterou si nemůžete dovolit vlastnit sami, použijte lehkou poznámku o správě a Developer Certificate of Origin, aby původ zůstal čistý, a rozsah držte tak úzký, aby vás odchod nestál nic než fork. Rychlost má větší význam než místo u stolu: těžkotonážní konsorcium vynechte, dokud sdílený základ přímo neohrozí vaše přežití.

**Malá firma.** Bez vlastního právníka nebo specialisty na standardy berte meziorganizační práci jako něco, k čemu se připojíte, ne co postavíte, a opřete se o stávající licenční podmínky a podmínky příspěvků neutrální nadace, místo abyste psali vlastní. Než podepíšete jakoukoli dohodu o sdílení dat, získejte odpovědi srozumitelným jazykem, co se sdílenými daty smíte dělat a kde dopadá odpovědnost, protože přešlap v soukromí nebo v soutěžním právu může stát víc, než spolupráce stojí za to. Upřednostňujte zavedené open-source nadace a zveřejněné standardy, které můžete přijmout z police, před dvoustrannými dohodami na míru, které musíte vyjednávat a hlídat.

**Podnik.** Spolupráci řiďte jako portfolio napříč mnoha týmy: registr každého konsorcia, nadace a společného podniku, do kterého patříte, nákladů a času lidí, které každý spotřebovává, a hodnoty, kterou vrací. Trvejte na neutrální úschově sdílených aktiv, právníky přezkoumaných antimonopolních hranicích a psaném modelu správy, aby dominantní partner nemohl ovládnout platformu, na které závisíte. Účast a příspěvky rozpočtujte výslovně a soukromé investice si nechte pro skutečnou konkurenční výhodu, zatímco náklady sdílejte na komoditním základu, který mají všichni.

**Státní správa.** Pravidla zadávání zakázek, povinnosti transparentnosti a veřejná odpovědnost utvářejí každé uspořádání, proto upřednostňujte otevřené standardy a neutrální správu, kterou žádný jediný dodavatel nemůže ovládnout, a v každé smlouvě vyžadujte přenositelnost dat a práva na odchod. Zveřejňujte správu, roadmapu a podmínky sdílení dat sdílených platforem, aby občané a dozorové orgány viděli, jak se služba provozuje, a sdílení dat mezi úřady opřete o výslovný právní základ a zábrany soukromí. Méně citlivé služby zapojte jako první, abyste model prokázali, a odpovědnost za závažná rozhodnutí ponechte jmenovanému veřejnému činiteli, místo abyste ji rozptýlili v konsorciu.

## Příklady

**Startup.** Tři startupy v rané fázi závisejí na téže open-source knihovně na parsování dat, kterou udržuje jediný přetížený dobrovolník, jehož vyhoření ohrožuje všechny. Místo aby ji každý potichu forknul, dohodnou se, že ji budou společně udržovat v neutrálním sdíleném repozitáři s lehkou psanou poznámkou o správě a Developer Certificate of Origin, aby příspěvky měly čistý původ. Spolupracují jen na komoditním parseru, své produkty drží pevně oddělené a začínají s úzkým rozsahem (jen bezpečnostní záplaty), aby vybudovali důvěru, než rozšíří, co sdílejí.

**Podnik.** Několik konkurujících dodavatelů cloudu a softwaru závisí na téže platformě pro orchestraci kontejnerů. Místo aby každý udržoval soukromý fork, přispějí ji do neutrální nadace s technickou řídicí komisí, psaným modelem správy a smlouvou o licenci přispěvatele. Každá firma dál ostře soutěží ve spravovaných službách stavěných nad platformou (koopetice), ale sdílejí náklady a směr společného jádra. To brání uzamčení u jediného dodavatele a udržuje zdravý základ, na který všichni spoléhají. Antimonopolní právníci potvrdí, že spolupráce se omezuje na sdílenou infrastrukturu, ne na trhy ani ceny.

**Státní správa.** Národní vláda postaví sdílenou platformu identity, aby se občané přihlásili jednou a dosáhli na služby mnoha úřadů. Platformu spravuje neutrální centrální orgán se zveřejněnou roadmapou a jasnými rozhodovacími právy, zatímco každý úřad zůstává samostatný a integruje se přes otevřená API a společné datové standardy (kapitoly 3.8, 7.1). Meziresortní **dohody o sdílení dat** přesně určují, co se smí sdílet, za jakým účelem a za jakých zábran soukromí (kapitola 4.5), takže data občana plynou jen tak, jak to dovoluje zákon a souhlas. Méně citlivé úřady se zapojí první, aby se vybudovala důvěra a model prokázal, než se připojí služby s vyššími sázkami.

## Obchodní zdůvodnění: motivace, ROI a TCO

Ekonomika meziorganizační spolupráce se točí kolem sdílených nákladů a síťových efektů. Základní motivací je, že základní technologie je drahá na stavbu a údržbu, ale mnohem cennější, když se sdílí. Sdružení investic do společné platformy nebo standardu rozkládá celkové náklady vlastnictví (**TCO**) na mnoho organizací, takže každá platí zlomek toho, co by stála soukromá stavba, a získá základ, který je interoperabilní se základy všech ostatních. Návratnost investic (**ROI**) pochází z předejitého zdvojování, rychlejšího uvedení na trh nad hotovým základem, sníženého uzamčení a silnější vyjednávací pozice vůči dodavatelům a z přístupu k talentům a nápadům za zdmi kterékoli jednotlivé organizace (kapitola 10.9).

Náklady jsou skutečné a často podceňované: režie správy a práva, čas lidí na smysluplnou účast, příspěvky zpět do společného statku a pomalejší rozhodování, než by dokázal jediný vlastník. Ve státní správě obchodní zdůvodnění přidává veřejnou hodnotu, protože sdílené platformy snižují roztříštěnost, krátí souhrnné výdaje napříč úřady a zlepšují zkušenost občanů, ale je třeba je zvážit proti odpovědnosti a riziku kolektivní setrvačnosti. Pastí na obou stranách je špatná kalibrace. Spolupracovat na tom, co je skutečnou konkurenční nebo suverénní výhodou, znamená promrhat odlišení. Odmítnout spolupráci na komoditních základech znamená platit plnou cenu sami za něco, co už celé odvětví postavilo. Nejsilnější zdůvodnění sdílí náklady na společném základu a soukromé investice si nechává tam, kde na kontrole opravdu záleží.

## Antivzory a úskalí

- **Černé pasažérství:** strany spotřebovávají sdílenou práci, ale nikdy nepřispívají, a hladoví tím společný statek, dokud nezchátrá (klasický [problém kolektivního jednání](https://en.wikipedia.org/wiki/Collective_action_problem), který zkoumala Ostromová).
- **Ovládnutí správy:** jeden velký nebo dobře vybavený člen potichu řídí spolupráci ke své soukromé výhodě a vyprazdňuje neutralitu.
- **Nesladěné pobídky:** strany vstupují s neslučitelnými cíli, které vyplavou, až když jsou přijaté závazky, a úsilí se zasekne.
- **Žádný neutrální domov:** sdílená aktiva drží jeden účastník, který je později může forknout, přelicencovat nebo stáhnout.
- **Vágní podmínky duševního vlastnictví:** začít stavět dřív, než jsou vyřešena vlastnictví, licence a patentová práva, a zaručit si tím pozdější spor.
- **Slepota k soutěžnímu právu:** konkurenti si pod rouškou „spolupráce“ vyměňují obchodně citlivé informace.
- **Divadlo spolupráce:** konsorcium, které se schází a publikuje, ale nikdy nedodá, a spotřebovává rozpočet i dobrou vůli.
- **Zmatení hranic:** brát práci napříč firmami jako práci uvnitř a předpokládat pravomoc řídit, která neexistuje.

## Model zralosti

- **Úroveň 1, Zahájení.** Spolupráce je příležitostná a řízená osobnostmi, spravovaná podáním ruky, bez psaných podmínek duševního vlastnictví, dat či správy. Rivalové spolupracují na sdílené závislosti jen z neformální dobré vůle. Funguje to, dokud neodejde klíčový člověk nebo nevznikne spor, pak se to zhroutí.
- **Úroveň 2, Rozvoj.** Některé spolupráce se opírají o výslovné dohody (licence, CLA nebo DCO, dohody o sdílení dat) s definovaným rozsahem a rozhodovacími právy, ale praxe je mezi týmy nekonzistentní. Jedna skupina svěří sdílené aktivum neutrálnímu domovu, zatímco druhá se stále spoléhá na podání ruky, a správa, kde existuje, je dvoustranná a těžká.
- **Úroveň 3, Standardizace.** Zdokumentovaný model platný pro celou organizaci řídí, jak spolupracujete: sdílená aktiva sídlí v neutrálních domovech (nadacích nebo centrálních orgánech) se zveřejněnou správou, roadmapami a rozhodovacími právy podle zásluh; před zahájením jakékoli společné práce se vyžaduje standardní kontrolní seznam podmínek licence, duševního vlastnictví, sdílení dat a soutěžního práva; interoperabilita stojí na otevřených standardech (kapitola 3.8). Pravidla se vynucují konzistentně, nenechávají se na uvážení jednotlivých týmů.
- **Úroveň 4, Řízení.** Portfolio spoluprací se měří a řídí proti základním hodnotám. Sledujete náklady a hodiny lidí u každého členství, příspěvky proti přínosům u každého sdíleného projektu, náklady ušetřené oproti soukromé stavbě a snížené uzamčení a hlídáte předstižné ukazatele ovládnutí správy, jako je podíl jednoho člena na commitech, křeslech v radě nebo rolích správců. Prahy pro ukončení nebo obnovení se stanovují předem, takže zaseklé konsorcium nebo vztah čistého příjemce se zachytí na dokladech, místo aby se hájil ze sentimentu.
- **Úroveň 5, Orchestrace.** Spolupráce je průběžně zlepšovaná strategická schopnost integrovaná napříč organizací. Utváříte standardy a nadace, místo abyste je jen spotřebovávali, udržujete zdravé společné statky, převažujete koopetici a odchod, jak se posouvá obraz trhu a rizik, a přizpůsobujete správu podle sledovaných metrik. Meziorganizační práce je klíčovou kompetencí: vzkvétající ekosystém GovTech nebo odvětví, ne sada odpojených projektů.

## Náměty k diskusi

- Které části vaší technologie jsou skutečnou konkurenční nebo suverénní výhodou a které komoditními základy, na jejichž stavbě byste měli sdílet náklady?
- Jak byste odhalili ovládnutí správy brzy, než dominantní člen potichu nasměruje spolupráci ke svým cílům?
- Jakou minimální psanou dohodu (duševní vlastnictví, data, rozhodovací práva) byste vyžadovali, než vložíte inženýrské úsilí do společného projektu?
- Jak u meziresortní iniciativy sdílení dat uspokojíte cíl dodání i právo na soukromí a ochranu dat (kapitola 4.5), aniž by se to zaseklo?
- Když velký přispěvatel hrozí odchodem ze sdílené platformy, jak vaše správa udrží spolupráci naživu, místo aby se zhroutila nebo byla ovládnuta?
- Kde vede čára mezi zdravou koopeticí a antimonopolním rizikem a kdo ve vaší organizaci je kvalifikovaný ji posoudit?

## Hlavní poznatky

- Meziorganizační spolupráce je společná práce nezávislých organizací bez sdílené pravomoci; vyslouží se správou, smlouvami a důvěrou, ne nařízením.
- Formu volte záměrně (konsorcium, nadaci, standardizační orgán, společný podnik, PPP, sdílenou platformu, dohodu o sdílení dat nebo koopetici), aby seděla cíli.
- Neutrální správa, jasná rozhodovací práva a výslovné podmínky příspěvků a duševního vlastnictví nezávislým stranám, včetně konkurentů, dovolují bezpečně spolupracovat.
- Technickým základem jsou interoperabilita a otevřené standardy (kapitola 3.8); bez nich spolupráce chátrá do křehkých integrací náchylných k uzamčení.
- Sdílení dat, soukromí (kapitola 4.5) a soutěžní právo smluvně ošetřete pečlivě, zejména když spolupracují konkurenti.
- Hlídejte způsoby selhání (černé pasažérství, ovládnutí správy a nesladěné pobídky) a správu i práva na odchod navrhněte, aby jim odolaly.
- Podnik i státní správa by měly sdílet náklady na společném základu a kontrolu si ponechat tam, kde skutečně žije výhoda a suverenita (kapitola 10.11).

## Reference a další četba

- Elinor Ostrom, *Governing the Commons: The Evolution of Institutions for Collective Action* (1990): the foundational study of how shared resources are sustained without central authority.
- Henry Chesbrough, *Open Innovation: The New Imperative for Creating and Profiting from Technology* (2003): collaboration across organizational boundaries as a source of innovation.
- The Apache Software Foundation: governance model, "The Apache Way," and meritocratic decision-making (apache.org).
- The Linux Foundation: neutral hosting and governance for large-scale open-source collaboration (linuxfoundation.org).
- Karim Lakhani and others, writing on open-source and community-based innovation; and Adam Brandenburger and Barry Nalebuff, *Co-opetition* (1996): the strategy of cooperating and competing at once.
- OpenSSF (Open Source Security Foundation) and the OpenChain standard (ISO/IEC 5230): cross-organisation approaches to supply-chain and licence compliance.
- Government digital service and GovTech literature on shared platforms and inter-agency data sharing (for example, national digital-service and open-standards guidance).
