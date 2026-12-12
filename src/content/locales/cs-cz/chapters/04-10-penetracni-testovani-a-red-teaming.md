# 4.10 Penetrační testování a red teaming

## Přehled a motivace

Můžete vybudovat každou kontrolu, kterou váš model hrozeb vyžaduje, a stejně nevědět, zda fungují. Dokumentace říká, že firewall ten port blokuje, revize kódu říká, že vstup se ověřuje, politika říká, že se vynucuje nejmenší oprávnění. Ofenzivní bezpečnost je způsob, jak zjistit, zda je něco z toho pravda, když na to zatlačí motivovaný útočník. Tato kapitola je o záměrném, autorizovaném útočení na vlastní systémy, abyste našli slabiny dřív než skutečný protivník.

Disciplína se táhne po spektru. Na lehkém konci leží [skenování zranitelností](https://en.wikipedia.org/wiki/Vulnerability_scanner): automatizované nástroje, které hledají známé chyby a chybné konfigurace. Uprostřed leží [penetrační testování](https://en.wikipedia.org/wiki/Penetration_test): zkušený člověk, který řetězí slabiny, aby prokázal zneužitelnost proti vymezenému cíli. Na vzdáleném konci leží [red teaming](https://en.wikipedia.org/wiki/Red_team): cílem řízená kampaň, která napodobuje skutečného protivníka napříč lidmi, procesy a technologií a testuje vaši schopnost detekce a reakce, nejen schopnost prevence. Každé odpovídá na jinou otázku a jejich záměna je nejčastějším způsobem, jak organizace plýtvají penězi a chlácholí se falešnou jistotou.

Tato kapitola stojí záměrně stranou od svých sousedů. Kapitola 4.4 pokrývá bezpečnostní provoz: obrannou, monitorovací stranu, která sleduje hrozby a reaguje na ně. Tato kapitola je ofenzivním protějškem, který testuje, zda ta obrana skutečně funguje. Kapitola 4.9 pokrývá bezpečný životní cyklus vývoje softwaru, kde se bezpečnost zabuduje do toho, jak se kód navrhuje a dodává; ofenzivní testování ověřuje výsledek tohoto cyklu zvenčí. Staví také na základech a kultuře z kapitoly 4.1 a praxi aplikační bezpečnosti z kapitoly 4.2.

Pro velké podniky je ofenzivní testování jak nástrojem snižování rizika, tak regulační povinností. Zpracovatelé plateb, banky a poskytovatelé zdravotní péče čelí výslovným požadavkům testovat. U státu sázky sahají k národní bezpečnosti a veřejné důvěře: protivníky tu jsou dobře vybavené státní mocnosti a systémy, na které míří, provozují volby, dávky a kritickou infrastrukturu. V obou prostředích hodnota nevychází ze zprávy, ale z toho, co opravíte a o kolik rychleji se naučíte odhalit příští vniknutí.

## Klíčové zásady

- Sladěte zakázku s otázkou: skenování, penetrační testování a red teaming odpovídají na různé věci.
- Než se kdokoli dotkne systému, získejte písemnou autorizaci a jasná pravidla zapojení.
- Nálezy nemají cenu, dokud nejsou napraveny a přetestovány; sledujte je jako každou jinou práci.
- Red team existuje, aby zlepšil blue team, ne aby vyhrál.
- Napodobujte skutečné protivníky a jejich techniky, ne obecné kontrolní seznamy.
- Měřte detekci a reakci, ne jen počet nalezených zranitelností.
- Pozor na divadlo: zakázka vymezená tak, aby prošla, vypadá impozantně a neprokazuje nic.

## Doporučení

### Pochopte spektrum ofenzivní bezpečnosti

Začněte pojmenováním, co kupujete. Skenování zranitelností je široké, automatizované a levné; provozujte ho průběžně proti svému souboru, abyste zachytili známé [Common Vulnerabilities and Exposures](https://en.wikipedia.org/wiki/Common_Vulnerabilities_and_Exposures) (CVE) a chybné konfigurace. Vytváří objem a falešné poplachy a neumí říct, zda je chyba v kontextu skutečně zneužitelná. Penetrační testování postaví zkušeného testera proti vymezenému cíli na pevné okno, kde řetězí slabiny, aby prokázal skutečný dopad: tento nález skeneru v kombinaci s tím slabým oprávněním dává administrátora domény. Odpovídá na „lze tuto konkrétní věc rozbít a jak moc“.

Red teaming odpovídá na větší otázku: „kdyby na nás mířil odhodlaný protivník, všimli bychom si toho a dokázali ho zastavit“. Je zaměřený na cíl (vynést tento soubor dat, dosáhnout na tento řídicí systém), pokrývá celou plochu útoku včetně lidí a fyzického přístupu a obvykle probíhá bez upozornění obránců. [Purple teaming](https://en.wikipedia.org/wiki/Red_team#Purple_team) boří zeď: red a blue pracují spolu v jedné místnosti, útočník spustí techniku a obránce sleduje, zda ji jeho nástroje zachytí, a ladí detekce v reálném čase. Purple teaming často přináší víc obranného zlepšení na dolar než skrytý red team, protože každá akce se stává vyučovací chvílí.

### Vědomě volte black-box, grey-box nebo white-box

Kolik testerovi řeknete, utváří, co se dozvíte. Testování typu black-box mu nedá nic kromě cíle a simuluje vnějšího útočníka bez vnitřních znalostí; je realistické, ale pomalé a testeři mohou spotřebovat celý rozpočet na průzkum, který by skutečný protivník dělal měsíce. Testování white-box předá zdrojový kód, architektonické diagramy a přihlašovací údaje a umožní testerovi jít do hloubky a pokrýt v dostupném čase víc. Grey-box sedí mezi: nějaké znalosti, nějaké údaje, napodobující útočníka, který si udělal domácí úkol, nebo zlovolného zasvěcence.

Pro většinu testování aplikací dává lepší návratnost grey-box nebo white-box, protože platíte za hloubku analýzy, ne za to, aby tester znovu objevil rozložení vašich podsítí. Black-box si nechte na případy, kdy je sama realističnost fáze objevování tím, co chcete testovat, například změřit, kolik se outsider dozví z vaší veřejné stopy. Buďte výslovní v tom, co objednáváte, protože zpráva z black-box testu, která našla málo, může znamenat, že jste v bezpečí, nebo že testerovi došel čas na perimetru.

### Pečlivě vymezte rozsah a sepište pravidla zapojení

Rozsah je místo, kde zakázky uspějí, nebo selžou. Dokument [pravidel zapojení](https://en.wikipedia.org/wiki/Rules_of_engagement) definuje, co je v rozsahu a co ne, které techniky jsou povoleny, testovací okno, zahrnuté systémy a sítě, požadavky na zacházení s daty a nouzové kontakty na obou stranách. Jmenuje produkční systémy, které jsou mimo meze nebo vyžadují péči, stanoví pravidlo pro zastavení, pokud tester najde něco akutně nebezpečného, a určí, co se stane, když narazí na skutečnou činnost útočníka nebo opravdu citlivá data.

Sepište eskalační cesty a „propustku z vězení“: autorizaci, kterou může tester předložit, pokud ho během zakázky osloví bezpečnostní pracovníci nebo policie. Předem se dohodněte, jak se budou nálezy ukládat a předávat, protože zpráva z penetračního testu je mapou, jak vás napadnout, a podle toho musí být chráněna. Úzký rozsah dává hluboké nálezy na malé ploše; široký rozsah dává mělké pokrytí velké. Vyberte záměrně a nikdy nedopusťte, aby se rozsah během zakázky potichu rozšiřoval bez nové autorizace.

### Autorizaci berte jako čáru mezi testováním a zločinem

Jediný čin, který odděluje penetračního testera od zločince, je autorizace. Přístup k systémům, ke kterým nemáte oprávnění, je trestný čin podle zákonů jako [Computer Fraud and Abuse Act](https://en.wikipedia.org/wiki/Computer_Fraud_and_Abuse_Act) ve Spojených státech a obdob jinde a dobré úmysly nejsou obhajobou. Autorizace musí přijít písemně od někoho, kdo má skutečnou pravomoc ji udělit, pokrývat přesně systémy a techniky v rozsahu a být podepsána před zahájením práce.

Systémy třetích stran to komplikují. Váš poskytovatel cloudu, dodavatelé softwaru jako služby a veškerá sdílená infrastruktura mohou mít vlastní pravidla testování a nemůžete autorizovat útok na aktiva, která nevlastníte. Zkontrolujte pravidla poskytovatele, kde je to vyžadováno, požádejte o povolení a testování udržujte uvnitř vlastního nájmu. Sociální inženýrství mířené na zaměstnance vyvolává etické a právní otázky souhlasu a psychické újmy, které musíte promyslet předem. V pochybnostech zapojte právníky; cena rozhovoru je zanedbatelná proti ceně incidentu neoprávněného přístupu.

### Zvažte vlastní týmy proti externím testerům

Vlastní red team zná vaše prostředí, buduje vztahy s obránci a může testovat průběžně, ne v ročních vlnách. Tato známost je zároveň omezením: sdílí vaše slepá místa a organizační předpoklady a o jeho nezávislosti lze pochybovat, když podléhá stejnému vedení jako systémy, které testuje. Externí firmy přinášejí svěží oči, specializované dovednosti a nezávislost, kterou auditoři a regulátoři často vyžadují, ale rozbíhají se pomalu, stojí víc za zakázku a po dodání zprávy odcházejí.

Většina vyspělých programů používá obojí. Vlastní týmy zajišťují průběžnou emulaci protivníků, ladění detekcí a hlubokou znalost prostředí, díky níž je purple teaming produktivní. Externí firmy poskytují periodické nezávislé ověření, splňují požadavky nezávislosti standardů jako PCI DSS a zkoušejí oblasti, které vaši vlastní lidé přestali vidět. Ať použijete kterékoli, trvejte na kvalifikovaných testerech: certifikace jako OSCP (Offensive Security Certified Professional) a prokázaná zkušenost znamenají víc než vyleštěná prodejní prezentace.

### Provozujte bug bounty a koordinované zveřejňování

Program [bug bounty](https://en.wikipedia.org/wiki/Bug_bounty_program) zve externí výzkumníky, aby hledali a hlásili zranitelnosti výměnou za uznání a odměnu. Dává průběžné, crowdsourcované testování v šíři dovedností, které byste nikdy nenajali najednou, a platíte jen za skutečné nálezy. Nenahrazuje strukturované penetrační testování, protože výzkumníci jdou za tím, co se platí, a mohou celé kategorie ignorovat, ale je mocným doplňkem, který vynáší kreativní útoky.

Než spustíte placený bug bounty, potřebujete politiku [koordinovaného zveřejňování zranitelností](https://en.wikipedia.org/wiki/Coordinated_vulnerability_disclosure): zveřejněný, snadno dohledatelný způsob, jak může kdokoli bezpečně nahlásit bezpečnostní problém, závazek nestíhat výzkumníky v dobré víře, definované lhůty odpovědí a vnitřní proces třídění a oprav toho, co přijde. Minimem je soubor security.txt a jasná adresa pro hlášení. Státní úřady stále častěji nařizují politiky zveřejňování zranitelností pro veřejně dostupné systémy a absence kanálu nezabrání výzkumníkům chyby nacházet; jen jim zabrání vám je bezpečně sdělit.

### Používejte předpoklad průniku a emulaci protivníků

Testování jen perimetru předpokládá, že útočník začíná venku, ale skutečné průniky často začínají vylákaným údajem nebo kompromitovaným notebookem už uvnitř. Cvičení s [předpokládaným průnikem](https://en.wikipedia.org/wiki/Breach_and_attack_simulation) (assumed breach) dá testerovi oporu, například přístup běžného zaměstnance, a ptá se, jak daleko se odtud dostane. Přímo tak testuje vnitřní segmentaci, detekci a kontroly plochy dopadu, místo abyste vše vsadili na perimetr, který bude nakonec překročen. Obvykle je to lepší využití času red teamu než sledovat, jak se drtí o zpevněný okraj.

Kampaň ukotvěte v chování skutečných protivníků pomocí [MITRE ATT&CK](https://en.wikipedia.org/wiki/MITRE_ATT%26CK), veřejné báze znalostí o taktikách a technikách, které útočníci skutečně používají, uspořádané od počátečního přístupu po exfiltraci. Emulace protivníka si vybere aktéra hrozeb, o němž je známo, že cílí váš sektor, reprodukuje jeho zdokumentované techniky a testuje, zda každý krok zachytíte a zastavíte. Je to mnohem užitečnější než obecný útok, protože mapuje vaši obranu proti konkrétním protivníkům, kterým čelíte, a vytváří nálezy, které umí vaše zpravodajství o hrozbách prioritizovat.

### Nálezy vracejte blue teamu a detekčnímu inženýrství

Smyslem útoku je lepší obrana. Každá akce red teamu je šancí zeptat se: vytvořily naše nástroje signál, viděl ho někdo a reagoval správně. Zakázky veďte tak, aby každá technika odpovídala detekci, kterou buď máte, potřebujete postavit, nebo naladit. To je detekční inženýrství: proměna chování útočníka ve spolehlivá upozornění a právě zde se hodnota red teamu násobí. Nález „během laterálního pohybu jsme nebyli odhaleni“ by se měl stát novým detekčním pravidlem, otestovaným opakováním techniky.

Stolní cvičení to rozšiřují na rozhodování. Shromážděte lidi, kteří by reagovali na skutečný incident, a projděte na papíře realistický scénář: kdo incident vyhlašuje, kdo mluví s právníky, kdo rozhodne o odpojení systému. Stolní cvičení jsou levná, odhalují mezery v rolích a komunikaci, které technické testy minou, a připravují lidi, na nichž nejvíc záleží, na chvíli, kdy naostro nastane řízení incidentů z kapitoly 9.3. Spárujte technický red teaming s pravidelnými stolními cvičeními, aby se procvičovaly jak nástroje, tak lidé.

### Sledujte nápravu a přetestování

Zpráva o zranitelnosti, na kterou nikdo nezareaguje, je závazkem, protože nyní vědomě provozujete chybu, kterou auditor může citovat. Každý nález zařaďte do běžného systému sledování práce s vlastníkem, závažností a termínem vázaným na riziko. Kritické nálezy dostávají nouzové zacházení; nižší se řadí do backlogu s poctivou prioritou. Metrikou, na které záleží, je doba nápravy, ne doba nahlášení.

Přetestování uzavírá smyčku. Po dodání opravy tester (nebo automatizovaná kontrola) potvrdí, že zranitelnost skutečně zmizela a že oprava neotevřela novou díru. Bez přetestování je „napraveno“ naděje, ne fakt, a mnoho nálezů se opakuje, protože oprava byla neúplná nebo je regrese znovu zavedla. Standardy jako PCI DSS tuto smyčku vyžadují výslovně. Přetestování zabudujte do smlouvy o zakázce, aby nebylo zapomenutým dodatkem.

## Kompromisy: výhody a nevýhody

| Přístup | Nejlépe se hodí pro | Výhody | Nevýhody |
|---|---|---|---|
| Skenování zranitelností | Průběžné pokrytí známých chyb | Levné, široké, automatizované, časté | Hlučné; neumí prokázat zneužitelnost |
| Penetrační testování | Prokázání dopadu na vymezený cíl | Hluboký lidský vhled; skutečné řetězce exploitů | Bodové; úzce vymezené; nákladné |
| Red teaming | Testování detekce a reakce | Realistické; procvičí lidi a procesy | Drahé; pomalé; potřebuje vyspělý blue team |
| Purple teaming | Rychlé zlepšování detekcí | Mnoho učení na dolar; spolupráce | Méně realistické; potřebuje oba týmy |
| Bug bounty | Trvalé crowdsourcované objevování | Platba za nález; rozmanité dovednosti | Nerovnoměrné pokrytí; zátěž třídění; potřebuje proces |

Jádrem napětí je realističnost versus rychlost učení. Skrytý red team je nejrealističtější test, jaký můžete provést, ale jeho lekce přicházejí pomalu a až po celé kampani a nevyzrálý blue team se z tiché porážky naučí málo. Purple teaming obětuje překvapení, aby maximalizoval rychlost zlepšování obránců. Druhé napětí je šíře versus hloubka: skenování pokrývá všechno mělce, kdežto penetrační test hluboce pokrývá úzký výsek. Vyspělé programy je vrství, místo aby volily jedno, s průběžným skenováním pod periodickým hlubokým testováním a občasnými kampaněmi red teamu v plném rozsahu. Špatným tahem je koupit jediný roční penetrační test, založit zprávu a prohlásit problém za vyřešený.

## Otázky k diskusi s týmem

1. **Když objednáváme ofenzivní testování, máme jasno, na kterou otázku se skutečně ptáme, a odpovídá jí zakázka?** Mnoho organizací si koupí „penetrační test“ a dostane sken zranitelností s lidsky napsaným shrnutím a pak věří, že otestovaly obranu, přitom jen zkontrolovaly známé chyby. Jiné objednají red team, když je jejich detekční schopnost tak nevyzrálá, že cvičení jen potvrdí, co už všichni věděli. Přineste poslední tři rozsahy zakázek a výsledné zprávy a ptejte se, zda každá odpověděla na otázku, kterou jste potřebovali zodpovědět: pokrytí známých zranitelností, zneužitelnost konkrétního cíle, nebo schopnost odhalit a reagovat na vniknutí. Odpověď by měla utvářet záměrnou směs skenování, penetračního testování a red či purple teamingu odpovídající vaší vyspělosti.

2. **Co se stane s nálezem, když zpráva dorazí, a jak bychom prokázali, že byl opraven?** Hodnota ofenzivní bezpečnosti je zcela v nápravě, přesto mnoho programů měří úspěch velikostí zprávy, ne zmenšením rizika. Dohledejte skutečný nález z poslední zakázky: kdo ho vlastnil, jak byl prioritizován vůči práci na funkcích, kdy byl opraven a zda někdo potvrdil, že oprava skutečně funguje. Neumíte-li tuto stopu předložit, vaše testování vytváří znalosti, podle nichž nejednáte, což je horší než nevědět, protože nyní jste vědomě vystaveni. Výstupem této diskuse by měl být sledovaný postup nápravy s vlastníky, termíny podle rizika a povinným přetestováním zabudovaným v každé smlouvě.

3. **Zlepšuje náš red team náš blue team, nebo jen počítá skóre?** Red team, který oslavuje nezachycené výhry a hromadí si své techniky, je zábavný a k ničemu. Vztah by měl být pod nepřátelským povrchem spolupracující: každá neodhalená technika by se měla stát novým detekčním pravidlem, každá úspěšná cesta by měla informovat segmentaci a oba týmy by měly společně debriefovat. Zeptejte se obránců, co se naučili z poslední zakázky red teamu a zda se v důsledku změnila nějaká konkrétní detekce nebo kontrola. Je-li poctivou odpovědí nic, platíte za divadlo a měli byste přejít k purple teamingu a emulaci protivníků výslovně vázané na detekční inženýrství.

4. **Máme před příští zakázkou písemnou autorizaci pro každé aktivum v rozsahu, včetně těch, která nevlastníme?** Autorizace je čára mezi penetračním testem a incidentem počítačové kriminality a ve velké organizaci systémy, kterých se tester dotkne, zřídka leží v jediné hranici vlastnictví: překlenují cloudové nájmy, platformy softwaru jako služby, spravované sítě a sdílenou infrastrukturu, kterou řídí partner nebo dodavatel. Protichůdným tlakem je rychlost, protože shánění podepsaného svolení a pravidel testování poskytovatelů je pomalé a láká ho při blížícím se termínu vynechat. Přineste návrh pravidel zapojení, inventář aktiv s jmenovaným vlastníkem u každého systému, příslušná pravidla testování cloudu a dodavatelů a podepsaný autorizační dopis, který tester může předložit, bude-li během zakázky osloven. U podnikové a státní práce je expozice akutní: neautorizované zkoumání sdílené platformy může porušit smlouvy, spustit regulační hlášení nebo se u veřejného úřadu stát titulkem o vládě útočící na systémy, na které neměla právo sahat, takže by právníci měli schválit, než kdokoli začne.

5. **Investujeme do vlastního red teamu, externích firem, nebo obojího a odpovídá rozdělení tomu, co skutečně potřebujeme?** Je to rozhodnutí postavit versus koupit se skutečnými penězi a víceletými důsledky: vlastní tým stojí platy a nástroje a poskytuje průběžnou emulaci protivníků a hlubokou znalost prostředí, zatímco externí firmy stojí víc za zakázku, ale přinášejí svěží oči, specializované dovednosti a nezávislost, kterou vyžadují auditoři a regulátoři. Napětím je, že každý kryje slepé místo druhého, takže brát je jako náhrady místo doplňků obvykle nechává mezeru. Přineste současné výdaje na každý, certifikace a prokázaný záznam lidí, kteří práci dělají, rytmus zakázek a požadavky na nezávislost, které vaše standardy ukládají. V regulovaném podniku mohou PCI DSS a obdobné režimy vynutit externí nezávislé testování bez ohledu na to, jak dobrý je váš vlastní tým; ve státní správě pravidla zakázek a potřeba nezaujatého posouzení před oprávněním k provozu často činí akreditovanou třetí stranu povinnou, ne volitelnou.

6. **Máme bezpečný kanál, kterým externí výzkumníci hlásí zranitelnosti, a jsme připraveni zvládnout, co přijde?** Velkou veřejně viditelnou organizaci už výzkumníci zkoumají, ať je zve, nebo ne, a jedinou otázkou je, zda vám to mohou bezpečně sdělit, nebo jsou nuceni zveřejnit či prodat, co najdou. Protiúvahou je připravenost: otevření politiky koordinovaného zveřejňování nebo placeného bug bounty vytváří příchozí hlášení a zátěž třídění a program, který platí za nálezy, které nikdy neopraví, je horší než žádný. Přineste současný soubor security.txt a adresu pro hlášení, máte-li, proces příjmu a třídění, lhůty odpovědí, k nimž se můžete poctivě zavázat, a kapacitu backlogu na nápravu příchozích věcí. Pro státní úřady je politika zveřejňování zranitelností na veřejných systémech stále častěji směrnicí, ne zdvořilostí, a pro podniky je dobře vedený bounty jak zdrojem kreativních nálezů, tak důkazem vyspělosti při prověrce zákazníka, takže rozhodnutí je méně o tom, zda mít kanál, než zda jste obsazeni, abyste ho ctili.

## Pohled podle sektoru

**Startup.** Vlastní red team si nemůžete dovolit, proto vrstvěte levné pokrytí. Zapojte skenování zranitelností do nasazovací pipeline, abyste při každém sestavení zachytili známé chyby závislostí, zveřejněte soubor security.txt a jednoduchou politiku koordinovaného zveřejňování, aby vás výzkumníci mohli zastihnout, a před prvním podnikovým obchodem objednejte u renomované firmy jediný grey-box penetrační test, s každým nálezem sledovaným až k potvrzené opravě. Na rychlosti záleží víc než na širokém programu: vyberte jeden test, který odemkne prodej nebo zavře vaše největší riziko, a zbytek nechte, dokud nevyrostete.

**Malá firma.** Bez bezpečnostního specialisty a s napjatým rozpočtem kupujte, nestavte. Použijte spravovanou službu skenování a najměte externí firmu na penetrační testy v mírném rytmu místo budování vlastní schopnosti a zajistěte, aby smlouva obsahovala přetestování, takže „opraveno“ je prokázáno, ne předpokládáno. Vaším nejhodnotnějším a nejlevnějším tahem je zveřejněný způsob, jak může kdokoli nahlásit chybu, plus disciplína rychlého záplatování, protože většina skutečných kompromitací firmy vaší velikosti přichází přes známé, nezáplatované slabiny.

**Podnik.** V měřítku je výzvou správa napříč mnoha týmy. Provozujte průběžné skenování pod periodickými nezávislými externími penetračními testy, které splňují standardy jako PCI DSS, udržujte vlastní red team pro průběžnou emulaci protivníků a purple teaming a nápravu spravujte jako sledované portfolio s vlastníky, termíny podle rizika a povinným přetestováním. Každou neodhalenou techniku vracejte do detekčního inženýrství a vytvářejte auditní důkazy, pokrytí, lhůty a míry uzavření, které očekává soulad a vaše představenstvo.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí celý program. Na veřejně dostupných systémech udržujte politiku zveřejňování zranitelností, jak stále častěji vyžadují směrnice, pro penetrační testování, které podmiňuje oprávnění systému k provozu, používejte akreditované nezávislé posuzovatele a emulaci protivníků modelujte na konkrétních aktérech státních mocností, které označují vaši zpravodajští partneři. S autorizací, rozsahem a zacházením s daty nakládejte se zvýšenou přísností, protože systémy provozují volby, dávky a kritickou infrastrukturu, a z přetestování udělejte podmínku pro ponechání jakéhokoli systému v provozu.

## Příklady

**Startup.** Dvacetičlenný fintech startup si nemůže dovolit vlastní red team, proto vrství, co může. Automatické skenování zranitelností běží při každém nasazení v pipeline a brzy zachytí známé chyby závislostí. Zveřejní soubor security.txt a jednoduchou politiku koordinovaného zveřejňování a po stabilizaci produktu otevře skromný bug bounty na veřejné platformě a platí skutečným výzkumníkům za skutečné chyby. Před podpisem prvního podnikového zákazníka objedná u renomované firmy grey-box penetrační test aplikace, každý nález sleduje do uzavření v běžném nástroji pro úkoly a zaplatí přetestování k potvrzení oprav. Tento vrstvený přístup dává důvěryhodné bezpečnostní pokrytí za cenu, kterou startup unese, a zpráva z penetračního testu se stává důkazem, který může sdílet při prověrce zákazníka.

**Podnik.** Nadnárodní maloobchodník zpracovávající platby kartou musí splnit PCI DSS, který vyžaduje interní i externí penetrační testování alespoň ročně a po významných změnách a navíc testování segmentace k prokázání, že prostředí držitelů karet je izolované. Provozuje průběžné skenování tisíců aktiv, objednává nezávislé externí penetrační testy pro splnění standardu a udržuje vlastní red team, který provádí cvičení s předpokládaným průnikem ukotvená v MITRE ATT&CK proti aktérům známým tím, že cílí maloobchod. Red team úzce spolupracuje s funkcí bezpečnostního provozu z kapitoly 4.4: každá neodhalená technika se stává tiketem detekčního inženýrství a čtvrtletní purple-team sezení ladí upozornění. Náprava se sleduje s termíny podle rizika a celý program vytváří auditní důkazy, které vyžaduje soulad z kapitoly 4.6.

**Státní správa.** Národní úřad provozující systémy dávek pro občany čelí protivníkům z řad státních mocností a veřejnému mandátu chránit citlivé osobní údaje. Na všech veřejně dostupných systémech udržuje politiku zveřejňování zranitelností, jak stále častěji vyžadují vládní směrnice, a dává výzkumníkům bezpečný kanál k hlášení chyb. Nezávislí posuzovatelé třetích stran provádějí penetrační testy jako součást autorizačního procesu, než jde jakýkoli systém do provozu, a průběžné monitorování zahrnuje trvalé skenování. Úřad provádí emulaci protivníků modelovanou na konkrétních skupinách hrozeb, které označují jeho zpravodajští partneři, a pravidelná stolní cvičení nacvičují reakci na incident a právní koordinaci, které by skutečný průnik vyžadoval. Nálezy napájejí formální program nápravy s nařízenými lhůtami a přetestování je podmínkou pro zachování oprávnění systému k provozu.

## Obchodní zdůvodnění: motivace, ROI a TCO

Návratností ofenzivní bezpečnosti je průnik, který jste neutrpěli. Vážný únik dat stojí miliony v přímé reakci, regulačních pokutách, právní odpovědnosti, odchodu zákazníků a poškození pověsti a nejdražším jediným faktorem je, jak dlouho vniknutí zůstává neodhaleno. Red teaming a purple teaming útočí na toto číslo přímo tím, že zužují mezeru mezi kompromitací a odhalením. Penetrační test, který najde zneužitelnou cestu k vaší zákaznické databázi, opravenou dřív, než ji najde útočník, zaplatí celý program mnohonásobně jediným odvráceným incidentem.

Jsou tu i tvrdé hnací síly. PCI DSS nařizuje penetrační testování každému, kdo nakládá s daty karet. Rámce a režimy státní autorizace vyžadují nezávislé posouzení před provozem i během něj. Podnikoví zákazníci požadují nedávné zprávy z penetračních testů jako podmínku smluv. V těchto případech testování není volitelné a otázkou je jen, zda z peněz, které stejně musíte vydat, vytěžíte skutečnou bezpečnostní hodnotu.

Celkové náklady vlastnictví zahrnují víc než poplatek za zakázku. Počítejte s nástroji a lidmi vlastního týmu, pokud ho stavíte, se zátěží třídění bug bounty a především s prací na nápravě, kterou nálezy vytvářejí a kde dopadají skutečné výdaje. Program, který objednává testy, ale podfinancuje opravy, je nejhorší z obou světů: zaplatí za špatné zprávy a pak zaplatí znovu, když je ignorovaný nález zneužit. Při přesvědčování vedení navažte testování na metriky, které sledují: střední dobu do odhalení, střední dobu nápravy, uzavřené nálezy auditu a snížení rizika u vašich nejkritičtějších aktiv.

## Antivzory a úskalí

- **Přejmenovaný sken:** prodej skenu zranitelností jako penetračního testu, dodání výstupu nástroje bez lidského ověření a řetězení exploitů.
- **Zpráva a zapomeň:** brát výstup jako cíl, nálezy založit a nikdy nesledovat nápravu ani přetestování.
- **Rozsah pro průchod:** zúžit zakázku tak, aby systémy s nejpravděpodobnějším selháním byly pohodlně mimo meze, a získat čistou zprávu, která nic neznamená.
- **Red team jako výsledková tabule:** nepřátelský tým, který hromadí techniky a oslavuje výhry, místo aby zlepšoval obránce.
- **Skrytý test nevyzrálého blue teamu:** tajný red team dřív, než máte jakoukoli detekční schopnost, takže cvičení prokáže jen to, co už jste věděli.
- **Bez autorizace nebo s mlhavým rozsahem:** zahájit práci bez písemného svolení nebo nechat rozsah vplížit do systémů, které nevlastníte, a koledovat si o právní katastrofu.
- **Posedlost perimetrem:** testovat jen vnější okraj a ignorovat realitu předpokládaného průniku, že útočníci začínají uvnitř.
- **Ignorování kanálu zveřejňování:** nemít bezpečný způsob, jak externí výzkumníci hlásí chyby, takže je zveřejní nebo prodají.
- **Metriky divadla:** počítat nalezené zranitelnosti místo sníženého rizika, zlepšené detekce a zkrácené doby nápravy.

## Model zralosti

- **Úroveň 1, zahájení:** Testování je občasné a reaktivní, často jediný roční penetrační test pro zaškrtnutí políčka nebo spuštěný až po incidentu. Zprávy se zakládají s malým dotahováním, náprava se nesleduje, neexistuje kanál zveřejňování a detekce skutečného vniknutí není otestovaná a pravděpodobně chybí.
- **Úroveň 2, rozvoj:** Skenování zranitelností a penetrační testování existují, ale mezi týmy jsou nekonzistentní: některé skupiny skenují průběžně, jiné vůbec. Nálezy se někde zachycují, ale vlastníci a termíny jsou děravé, přetestování je ad hoc a kanál koordinovaného zveřejňování může existovat pro některé systémy, ne pro celý soubor.
- **Úroveň 3, standardizace:** Ofenzivní testování je zdokumentovaný program vynucovaný v celé organizaci, ne událost. Skenování běží průběžně pod plánovanými penetračními testy objednávanými v definovaném rytmu a po velkých změnách, pravidla zapojení a autorizace jsou standardní praxí, každý nález se sleduje do uzavření s vlastníkem a termínem podle rizika, přetestování je povinné a politika koordinovaného zveřejňování pokrývá všechny veřejně dostupné systémy.
- **Úroveň 4, řízení:** Program se měří a řídí proti základním hodnotám. Sledujete střední dobu do odhalení a nápravy, procento technik red teamu, které vyvolaly signál, pokrytí detekcí proti technikám MITRE ATT&CK relevantním pro váš sektor, míry opakování nálezů a doby odpovědí na zveřejnění a každou metriku porovnáváte s cílem a jednáte, když se odchýlí. Cvičení s předpokládaným průnikem a emulace protivníků jsou rutinou, red team působí průběžně, nálezy napájejí detekční inženýrství a rozhodnutí ano či ne stojí na důkazech, ne na názoru.
- **Úroveň 5, orchestrace:** Red a purple teaming jsou integrovány napříč organizací a jsou adaptivní. Každá technika odpovídá otestované detekci, emulace protivníků sleduje konkrétní aktéry, kteří právě cílí váš sektor, jak se posouvá zpravodajství, a program průběžně zpřesňuje rozsah, techniky i metriky, jak se učí. Ofenzivní testování, bezpečnostní provoz, detekční inženýrství a reakce na incidenty fungují jako jedna smyčka, která v čase měřitelně zužuje mezeru mezi kompromitací a odhalením.

## Náměty k diskusi

1. Kdyby dnes skutečný útočník získal oporu jako běžný zaměstnanec, jak daleko by došel, než by si někdo všiml, a jak to víte?
2. Které z posledních zakázek byly skutečně realistické a které byly vymezené tak, aby pravděpodobná selhání byla pohodlně mimo meze?
3. Kolik nálezů z předchozího testu je stále otevřených a co to říká o tom, zda je skutečným úzkým hrdlem testování, nebo náprava?
4. Mají externí výzkumníci bezpečný a zřejmý způsob, jak vám nahlásit zranitelnost, a co se stane, když hlášení přijde?
5. Kdy naposledy vaši zasahující nacvičili průnik na papíře a odhalilo stolní cvičení mezery, které technické testy minuly?
6. Měříte nalezené zranitelnosti, nebo zlepšenou detekci a snížené riziko?

## Hlavní poznatky

- Ofenzivní bezpečnost je spektrum: skenování nachází známé chyby, penetrační testování prokazuje zneužitelnost a red teaming testuje detekci a reakci. Sladěte zakázku s otázkou.
- Písemná autorizace a jasná pravidla zapojení jsou čárou mezi bezpečnostním testováním a zločinem; nikdy je nevynechávejte, zejména u systémů, které plně nevlastníte.
- Hodnota je v nápravě a přetestování, ne ve zprávě. Každý nález sledujte s vlastníkem, termínem podle rizika a potvrzenou opravou.
- Red team existuje, aby zlepšil blue team. Nálezy vracejte do detekčního inženýrství, upřednostňujte purple teaming a cvičení s předpokládaným průnikem a kampaně ukotvěte ve skutečných technikách protivníků přes MITRE ATT&CK.
- Měřte detekci a reakci, ne jen počty zranitelností, a pozor na zakázky vymezené tak, aby prošly, které vytvářejí útěchu bez bezpečnosti.

## Reference a další četba

- Georgia Weidman, *Penetration Testing: A Hands-On Introduction to Hacking*
- Peter Kim, *The Hacker Playbook 3: Practical Guide to Penetration Testing*
- Jim O'Gorman, Devon Kearns, and Mati Aharoni, *Metasploit: The Penetration Tester's Guide*
- Joe Vest and James Tubberville, *Red Team Development and Operations: A Practical Guide*
- MITRE, *MITRE ATT&CK* framework and knowledge base
- Payment Card Industry Security Standards Council, *PCI DSS Requirements and Testing Procedures* and *Penetration Testing Guidance*
- National Institute of Standards and Technology, *NIST SP 800-115: Technical Guide to Information Security Testing and Assessment*
- Dafydd Stuttard and Marcus Pinto, *The Web Application Hacker's Handbook*
