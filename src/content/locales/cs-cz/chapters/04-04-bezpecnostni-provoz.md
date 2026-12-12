# 4.4 Bezpečnostní provoz

## Přehled a motivace

Prevence je nutná, ale nikdy nestačí. Odhodlaní protivníci, nové zranitelnosti i obyčejná lidská chyba znamenají, že některé hrozby vaší obranou proklouznou. Bezpečnostní provoz je disciplína, jak je rychle najít, dobře na ně reagovat a to, co se naučíte, vracet do silnější obrany. Je to rozdíl mezi incidentem zadrženým za minuty a incidentem, který hnisá měsíce, než si ho někdo všimne.

Ve velké organizaci musí bezpečnostní provoz fungovat v měřítku a rychlosti. Tisíce služeb vytvářejí oceány logů. Každý týden se zveřejní stovky nových zranitelností. Nasazování nikdy nekončí. Ruční, řemeslný provoz prostě nestačí držet krok. Odpovědí je začlenit bezpečnost do dodávací pipeline ([DevSecOps](https://en.wikipedia.org/wiki/DevSecOps)), automatizovat detekci a reakci a vypěstovat svaly ke klidnému zvládání incidentů, když udeří. Pro stát nese bezpečnostní provoz také zákonné povinnosti: nařízené lhůty hlášení incidentů, koordinované zveřejňování zranitelností a forenzní důslednost, která obstojí při právním přezkumu.

Tato kapitola pokrývá začlenění bezpečnosti do pipeline, správu zranitelností a záplatování, reakci na incidenty a forenzní analýzu, provoz detekce pomocí [SIEM](https://en.wikipedia.org/wiki/Security_information_and_event_management) a SOAR a ověřování obrany pomocí red a purple teamingu a [penetračního testování](https://en.wikipedia.org/wiki/Penetration_test).

## Klíčové zásady

- **Automatizujte rutinu.** Stroje řeší skenování, korelaci a opakované reakce, aby se lidé soustředili na úsudek.
- **Posuňte bezpečnost do pipeline.** Testování a brány žijí v [CI/CD](https://en.wikipedia.org/wiki/CI/CD) (kontinuální integraci a kontinuálním dodávání) a dávají rychlou zpětnou vazbu tam, kde inženýři už pracují.
- **Předpokládejte průnik a připravte se.** Reakci na incidenty nacvičujte dřív, než ji potřebujete; incident není čas na improvizaci.
- **Měřte a zkracujte čas.** Střední doba do odhalení a střední doba reakce jsou metriky, na nichž nejvíc záleží.
- **Učení bez obviňování.** Každý incident a téměř-nehoda se stává lekcí, která zpevní systém, ne hledáním někoho k potrestání.
- **Obranu ověřujte protivnicky.** Testujte bezpečnost tak, jak by to dělali skuteční útočníci, a pak opravte, co najdou.
- **Detekční inženýrství je produkt.** S detekcemi zacházejte jako s kódem: verzovaným, testovaným a průběžně zlepšovaným.

## Doporučení

### Zabudujte DevSecOps do pipeline

Automatizované bezpečnostní testování začleňte přímo do kontinuální integrace a dodávání, aby se zpětná vazba k inženýrům dostala během minut:

- **[SAST](https://en.wikipedia.org/wiki/Static_application_security_testing)** (statické testování bezpečnosti aplikací) analyzuje zdrojový kód na zranitelné vzorce při commitu.
- **[DAST](https://en.wikipedia.org/wiki/Dynamic_application_security_testing)** (dynamické testování bezpečnosti aplikací) zkouší běžící aplikaci na zneužitelné chyby.
- **SCA** (analýza složení softwaru) označí známě zranitelné závislosti.
- **Skenování IaC** kontroluje infrastrukturu jako kód na nebezpečné konfigurace před nasazením.
- **Skenování tajemství** brání přihlašovacím údajům v průniku do repozitáře.

Tyto nástroje nemilosrdně laďte, abyste udrželi falešné poplachy pod kontrolou. Skener, který volá na vlka, se začne ignorovat. Nastavte brány podle rizika: blokujte u nálezů vysoké závažnosti a vysoké jistoty a ostatní sledujte bez zastavení dodávky. Chcete rychlý, důvěryhodný signál, ne stěnu šumu.

### Zranitelnosti spravujte a záplatujte systematicky

Stálý proud zranitelností žádá systematický, prioritizovaný proces, ne novou paniku s každým titulkem.

- Udržujte přesný inventář aktiv, abyste věděli, co může daná zranitelnost zasáhnout.
- Nápravu prioritizujte podle skutečného rizika: kombinujte závažnost, zneužitelnost (zneužívá se už v praxi?), expozici a kritičnost aktiva, místo záplatování jen podle surového skóre.
- Definujte a vynucujte **SLA nápravy** (dohody o úrovni služeb) podle úrovně závažnosti a měřte jejich dodržování.
- Záplatování automatizujte tam, kde to lze bezpečně, zejména u infrastruktury a závislostí.
- Provozujte program **koordinovaného zveřejňování zranitelností** s jasným kanálem pro příjem a tam, kde je to vhodné, i [bug bounty](https://en.wikipedia.org/wiki/Bug_bounty_program), aby externí výzkumníci mohli chyby hlásit zodpovědně, místo aby je vysypali veřejně.

### Připravte se na reakci na incidenty a provádějte ji

Když udeří incident, nacvičený proces má větší cenu než jakýkoli nástroj.

- Udržujte **plán reakce na incidenty** s definovanými rolemi (velitel incidentu, vedoucí komunikace, vyšetřovatelé), klasifikacemi závažnosti a eskalačními cestami.
- Stanovte jasné fáze: **příprava, detekce a analýza, zadržení, odstranění, obnova a poincidentní revize.**
- Důkazy pro **[forenzní analýzu](https://en.wikipedia.org/wiki/Digital_forensics)** uchovávejte řádně: zachyťte logy, paměť a obrazy disků se zdokumentovaným řetězcem nakládání, aby zjištění obstála před právem a analýza byla spolehlivá.
- **Komunikaci o průniku** plánujte předem: kdo informuje zákazníky, regulátory a veřejnost, v jakých lhůtách, se zapojením právníků a PR. Regulační hodiny (často 72 hodin i méně) začínají tikat při odhalení.
- Pravidelně pořádejte **stolní cvičení (tabletop)**, aby tým plán znal dřív než skutečnou krizi, a veďte poincidentní revize bez obviňování, z nichž vzejdou konkrétní zlepšení.

### Provozujte detekci pomocí SIEM a SOAR a detekce navrhujte inženýrsky

Svažte své bezpečnostní signály dohromady a jednejte podle nich v měřítku.

- Použijte **SIEM** (správu bezpečnostních informací a událostí) k agregaci a korelaci logů a událostí z celého souboru a vynášení podezřelých vzorců.
- Použijte **SOAR** (orchestraci, automatizaci a reakci v oblasti bezpečnosti) k automatizaci třídění a playbooků reakce: obohacování upozornění, izolaci hostů, vypínání přihlašovacích údajů a otevírání případů bez čekání na člověka u rutinních kroků.
- Provozujte **detekční inženýrství**: detekční pravidla berte jako verzovaný, testovaný kód sladěný s rámcem jako [MITRE ATT&CK](https://en.wikipedia.org/wiki/MITRE_ATT%26CK), měřte jejich míry pravých a falešných poplachů a průběžně zlepšujte pokrytí skutečných technik protivníků.
- Zajistěte úplné, proti manipulaci odolné logování napříč aplikacemi a infrastrukturou; co nelogujete, to nezachytíte.

### Ověřujte obranu pomocí red a purple teamingu a penetračního testování

Testovat obranu tak, jak by to dělal útočník, je jediný způsob, jak vědět, že skutečně funguje.

- **Penetrační testování** poskytuje zaměřené, bodové posouzení konkrétních systémů, často kvůli souladu.
- **[Red teaming](https://en.wikipedia.org/wiki/Red_team)** simuluje realistického protivníka sledujícího cíle napříč vaším prostředím a testuje detekci a reakci i prevenci.
- **Purple teaming** spojuje útočníky (red) a obránce (blue) ke spolupráci, takže každý simulovaný útok okamžitě zlepšuje detekce a kontroly a z cvičení se stává trvalá schopnost.
- Všechna zjištění vracejte do detekčního inženýrství, nápravy a školení.

## Kompromisy: výhody a nevýhody

| Rozhodnutí | Výhody | Nevýhody |
|---|---|---|
| Blokující brány v pipeline | Zabrání dodání známých problémů | Tření, falešné poplachy frustrují týmy |
| Neblokující skenování | Malé tření, rychlé dodávky | Problémy mohou odejít; vyžaduje disciplínu je opravit |
| Vlastní SOC | Hluboký kontext, plná kontrola | Drahé, těžko obsadit 24/7 |
| Spravovaná detekce a reakce | Pokrytí 24/7, odbornost po ruce | Méně kontextu, závislost na dodavateli |
| Automatizované záplatování | Rychlé, zavírá okna | Riziko rozbíjejících změn |
| Časté red teaming | Realistické ověření, najde skutečné mezery | Nákladné, náročné na zdroje |
| Program bug bounty | Crowdsourcované nálezy, dobré pokrytí | Zátěž třídění, náklady odměn, šum |

Jádrem napětí je rychlost versus jistota a pokrytí versus náklady. Blokující brány a automatizované záplatování maximalizují jistotu, ale přidávají tření a riziko. Neblokující přístupy postupují rychleji, ale závisejí na dotahování. Nepřetržitá detekce je v měřítku nezbytná, ale drahá na vlastní stavbu, což mnoho organizací tlačí k hybridním modelům. Udržitelná cesta automatizuje rutinu s vysokou jistotou, lidskou pozornost šetří pro skutečný úsudek a rovnováhu neustále ladí podle měřených výsledků, ne podle strachu.

## Otázky k diskusi s týmem

1. **Jaká jsou vaše SLA nápravy podle závažnosti a co je skutečně vynucuje?** Stálý proud zranitelností potřebuje systematický, prioritizovaný proces, ne novou paniku s každým titulkem, a SLA podle úrovně závažnosti jsou tím, jak držet krok. Rozhodněte o svých lhůtách (například kritické ve dnech, vysoké v týdnech) a stejně důležité je, jak měříte dodržování a kdo odpovídá, když termín sklouzne. Prioritizujte podle skutečného rizika, kombinujte závažnost se zneužitelností v praxi, expozicí a kritičností aktiva, místo záplatování podle surového skóre CVSS. Přineste současný backlog otevřených nálezů seřazených podle stáří a závažnosti, protože nezáplatované kritické za lhůtou jsou důkazem, na kterém záleží. Nemá-li SLA vynucování ani vlastníka, je to přání a skenování bez nápravy jen buduje auditní dluh a falešný pocit bezpečí.

2. **Když incident udeří ve dvě ráno, kdo je velitel incidentu a jak rychle začnou běžet regulační hodiny?** Nacvičený proces má větší cenu než jakýkoli nástroj, proto potřebujete jmenované role (velitele incidentu, vedoucího komunikace, vyšetřovatele), definované úrovně závažnosti a eskalační cesty sepsané před krizí. Regulační hodiny často běží 72 hodin i méně a začínají při odhalení, proto předem rozhodněte, kdo informuje zákazníky, regulátory a veřejnost, a ověřte, že právníci a PR jsou v obraze. Uchování forenzních důkazů se zdokumentovaným řetězcem nakládání musí proběhnout dřív, než někdo přestaví kompromitovaný host, jinak ztratíte schopnost pochopit nebo prokázat, co se stalo. Přineste datum posledního stolního cvičení, protože bylo-li dávno nebo nikdy, váš plán není otestovaný. Pro státní týmy zákonné lhůty hlášení z toho dělají povinnost, proto nacvičujte i cestu oznámení, ne jen technickou reakci.

3. **Které rutinní reakční kroky necháte SOAR provést bez člověka v procesu?** Automatizace je násobič síly, který štíhlému týmu umožňuje pokrýt velký soubor, a metrikou, na které záleží, je střední doba reakce, kterou automatizované playbooky umějí zkrátit z hodin na minuty. Rozhodněte, kterým akcím s vysokou jistotou (izolaci hosta, odvolání přihlašovacího údaje, otevření případu) věříte, že poběží automaticky, a které potřebují napřed lidský úsudek. Rizikem je falešný poplach spouštějící rušivou akci, proto automatizaci navažte na kvalitu detekce a nemilosrdně laďte, protože systém, který volá na vlka, se vypne. Přineste současný objem upozornění a míru falešných poplachů, protože tato čísla říkají, které playbooky je dnes bezpečné automatizovat. Čeká-li každý krok reakce na člověka, neudržíte v měřítku krok a doba pobytu útočníka, která pohání náklady průniku, zůstane dlouhá.

4. **Které nálezy v pipeline blokují vydání, které se jen sledují a kdo udržuje míru falešných poplachů dost nízko, aby inženýři bráně stále věřili?** Skener, který volá na vlka, se ignoruje, a jakmile inženýři ztratí v bránu víru, lobbují za její odstranění, takže hodnota DevSecOps stojí na kvalitě signálu, ne na hrubém pokrytí. Napětí je skutečné: blokujete-li příliš málo, zranitelný kód odejde; blokujete-li příliš moc, přidáte tření, zpomalíte dodávky a spálíte dobrou vůli. Přineste míry pravých a falešných poplachů u každého skeneru (SAST, DAST, SCA, IaC a skenování tajemství), jak často týmy bránu přepisují nebo potlačují, a stáří nálezů, které jen sledujete bez opravy. U podniku nebo státního orgánu provozujícího stovky pipelines nastavte politiku blokovat versus sledovat centrálně a laďte ji daty, protože brány libovolně odlišné mezi týmy vytvářejí jak auditní mezery, tak pocit, že bezpečnost je vrtkavá.

5. **Jak jste si jisti, že vaše detekce stále pokrývají techniky, které by skutečný útočník použil, a kdo je vlastní jako testovaný, verzovaný kód?** Detekce tiše chátrají, jak se vyvíjí vaše prostředí i protivníci, takže sada pravidel, která loni vypadala úplně, může ztratit pokrytí dávno předtím, než incident mezeru konečně odhalí. Brát detekce jako kód, verzovaný, testovaný a namapovaný na rámec jako MITRE ATT&CK, odlišuje inženýrskou praxi od hromady zastaralých upozornění, ale soupeří o stejný vzácný čas analytiků jako živé třídění. Přineste současnou mapu pokrytí ATT&CK, měřenou míru pravých a falešných poplachů hlavních detekcí a výsledky posledního purple-team cvičení, protože společné testování red a blue je nejrychlejší způsob, jak prokázat, které detekce skutečně vystřelí. V podnikovém a státním prostředí, kde může být rámec nařízen, navažte každou detekci na jmenovaného vlastníka a rytmus revizí, protože pokrytí, které nikdo neudržuje, je pokrytí, o němž zjistíte ztrátu až po průniku.

6. **Stavíte detekci a reakci vlastními silami, kupujete spravovanou detekci a reakci, nebo to mícháte a spočítali jste, kolik stojí skutečné nepřetržité pokrytí?** Doba pobytu pohání náklady průniku, takže nepokryté hodiny (noci, víkendy, svátky) jsou přesně tehdy, kdy neodhalený vetřelec nadělá nejvíc škody, a přitom obsadit provozní bezpečnostní centrum 24/7 vlastními silami je drahé a těžko udržitelné. Obchod je kontext a kontrola versus cena a rychlost získání pokrytí: vlastní tým zná váš soubor hluboce, ale staví se pomalu a draze, zatímco spravovaný poskytovatel dá okamžitou odbornost nepřetržitě za cenu tenčího kontextu a závislosti na dodavateli. Přineste současné hodiny pokrytí, střední dobu odhalení a reakce mimo pracovní dobu, objem upozornění a poctivý odhad, zda dokážete najít a udržet analytiky, které vlastní centrum potřebuje. U státu a regulovaných podniků zvažte rezidenci dat, personální prověrky a zákonné povinnosti hlášení, které poskytovatel musí umět splnit, a ověřte, že smlouva zachovává forenzní důslednost a řetězec nakládání, jaké právní řízení vyžaduje.

## Pohled podle sektoru

**Startup.** Na prvním místě je rychlost a přežití, proto kupujte bezpečnost jako vedlejší produkt nástrojů, které už provozujete, místo obsazování provozu. Zapojte bezplatné skenery do CI, abyste úniky tajemství a známě zranitelné závislosti zablokovali už při commitu, logy posílejte do levné spravované služby s hrstkou upozornění s vysokou hodnotou a napište jednostránkový plán pro incidenty (komu volat, jak rotovat přihlašovací údaje, udělat snímek před přestavbou) dřív, než ho budete potřebovat. Vaším nejvzácnějším zdrojem je inženýrská pozornost, proto automatizujte rutinu a odolejte stavbě provozního bezpečnostního centra, které neudržíte v chodu.

**Malá firma.** Bez vyhrazeného bezpečnostního specialisty a s napjatým rozpočtem se opřete o spravovanou detekci a reakci a o bezpečnostní funkce už zabudované ve vašich platformách. Za návyky s největší pákou považujte záplatování a inventář aktiv: vězte, co provozujete, udržujte to aktuální a vynucujte jednoduchý termín nápravy podle závažnosti. Upřednostňujte dodavatele, kteří za vás zajistí nepřetržité monitorování, příjem koordinovaného zveřejňování a forenzní zachycení, a nacvičujte jedinou věc, kterou nelze outsourcovat, totiž rozhodnutí, kdo vyhlašuje incident a kdo mluví se zákazníky.

**Podnik.** Výzvou je konzistence napříč mnoha týmy a stovkami pipelines: sdílená politika bran blokovat versus sledovat, SLA nápravy vynucovaná v celé organizaci, platforma SIEM a SOAR s měřenými detekcemi a purple teaming, který z každého cvičení udělá nové pokrytí. Bezpečnostní provoz spravujte jako portfolio s dashboardy pro střední dobu odhalení a reakce, dodržování SLA a přesnost detekcí a vědomě rozhodněte, kde vlastní hloubka poráží spravované měřítko. Náklady lidského dohledu při třídění a ladění rozpočtujte výslovně, protože automatizace úsilí přesouvá, neodstraňuje.

**Státní správa.** Pravidla zadávání zakázek, transparentnost a veřejná odpovědnost utvářejí každou volbu. Zákonné lhůty hlášení incidentů a koordinované zveřejňování zranitelností jsou povinnosti, ne volby, proto nacvičujte cestu oznámení národnímu orgánu stejně pečlivě jako technickou reakci a forenzní důkazy uchovávejte s řetězcem nakládání, který obstojí při právním přezkumu. Upřednostňujte smlouvy, které zachovají přenositelnost detekční logiky a dat, vyžadujte, aby každý spravovaný poskytovatel splňoval požadavky na rezidenci a prověrky, a počítejte s tím, že posouzení red teamu a průběžné skenování budou napájet proces autorizace, kterému může veřejnost věřit.

## Příklady

**Startup.** Startup bez provozního bezpečnostního centra zapojí bezplatné skenery do CI pipeline, takže se úniky tajemství a známě zranitelné závislosti zachytí při commitu a blokují jen nálezy s vysokou jistotou, aby dva inženýři neutonuli v šumu. Napíšou jednostránkový plán pro incidenty dřív, než ho potřebují: komu volat, jak rotovat přihlašovací údaje a udělat snímek kompromitovaného hosta před jeho přestavbou, aby se dozvěděli, co se stalo. Logy posílají do levné spravované služby a nastaví několik upozornění na události, které by skutečně signalizovaly průnik, takže se problém ukáže za hodiny, ne za měsíce, které trvá si ho všimnout náhodou.

**Podnik.** Firma poskytující software jako službu spouští SAST, SCA, skenování IaC a tajemství v každé pipeline, blokuje jen nálezy vysoké závažnosti a vysoké jistoty a ostatní sleduje na dashboardu se SLA nápravy. SIEM napájí platformu SOAR, která při upozorněních s vysokou jistotou automaticky izoluje hosty a odvolává přihlašovací údaje, a zkracuje tak střední dobu reakce z hodin na minuty. Čtvrtletní purple-team cvičení proti technikám MITRE ATT&CK přímo vytvářejí nová detekční pravidla a soustavně zacelují mezery v pokrytí.

**Státní správa.** Federální úřad provozuje bezpečnostní provozní centrum (SOC) s nařízeným hlášením incidentů národnímu kybernetickému orgánu v zákonných lhůtách. Provozuje program koordinovaného zveřejňování zranitelností s veřejným kanálem pro příjem, jak vyžaduje politika, a forenzní důkazy uchovává přísnými postupy řetězce nakládání vhodnými pro právní řízení. Roční posouzení red teamu a průběžné skenování zranitelností napájejí probíhající autorizaci úřadu a jeho SLA nápravy podle rizika.

## Obchodní zdůvodnění: motivace, ROI a TCO

Téměř vše na argumentu pro bezpečnostní provoz se stahuje k době pobytu: čím déle útočník zůstává neodhalen, tím víc průnik stojí. Studie soustavně ukazují, že rychle zadržené incidenty stojí dramaticky méně než ty, které se táhnou měsíce. Celkové náklady vlastnictví zahrnují nástroje (SIEM, SOAR, skenery), personál nebo spravované služby pro detekci a reakci a čas na stavbu a nácvik procesů incidentů. Proti tomu stojí cena neinvestování: průnik odhalený pozdě, šířící se systémy, přitahující regulační pokuty, povinná oznámení, soudní spory a poškození pověsti, to vše zhoršené chaosem nenacvičené reakce.

Návratnost pochází z rychlejšího odhalení a reakce, z automatizace, která štíhlému týmu umožňuje pokrýt velký soubor, a ze zlepšení prevence vracených z každého incidentu a cvičení. DevSecOps se zejména vyplácí zachycováním problémů v pipeline, kde jsou levné, místo v produkci, kde jsou drahé a veřejné. Při přesvědčování vedení vyčíslete současnou střední dobu odhalení a reakce, ukažte, jak souvisí s dobou pobytu a náklady, a automatizaci rámujte jako násobič síly, který se vyhne růstu počtu lidí souběžně se souborem. U státu zdůrazněte, že zákonné povinnosti hlášení a zveřejňování dělají vyspělý provoz nevolitelným.

## Antivzory a úskalí

- **Únava z upozornění.** Tolik upozornění, že analytici vypnou a přehlédnou to skutečné.
- **Skenování bez nápravy.** Vytváření nálezů, které nikdo neopraví, s falešným pocitem bezpečí a auditním dluhem.
- **Žádný plán pro incidenty.** Improvizace během krize, promarnění kritických minut a špatné zacházení s důkazy.
- **Ničení důkazů.** Přestavba kompromitovaného hosta před forenzním zachycením, a tím ztráta schopnosti pochopit nebo prokázat, co se stalo.
- **Kultura obviňování v revizích.** Trestání zasahujících, takže příští incident bude skrytý nebo řešený obranně.
- **Penetrační test jen kvůli souladu.** Jediný roční test pro uspokojení auditora, se zjištěními ignorovanými do dalšího roku.
- **Blokující brány s mnoha falešnými poplachy.** Nahlodávání důvěry, dokud inženýři nepožadují jejich úplné odstranění.
- **Detekce nastav a zapomeň.** Pravidla, která chátrají, jak se prostředí a protivníci vyvíjejí, a tiše ztrácejí pokrytí.

## Model zralosti

**Úroveň 1: Zahájení.** Bezpečnostní provoz je ad hoc a reaktivní. Bezpečnostní testování je ruční a vzácné a chybí centrální logování i SIEM. Žádný plán pro incidenty neexistuje, takže se reakce improvizuje za pochodu. Záplatuje se, jen když to vynutí titulek, a obrana se nikdy protivnicky netestuje.

**Úroveň 2: Rozvoj.** Objevují se základní postupy, ale mezi týmy jsou nekonzistentní. Některé pipelines spouštějí skenery, jiné žádné, a centrální logování existuje po kouskách. Základní plán pro incidenty je sepsán, ale zřídka nacvičován, záplatování se řídí volnými lhůtami a roční penetrační test uspokojí soulad, aniž by hodně změnil. Pokrytí a důslednost závisejí na tom, kterého týmu se ptáte.

**Úroveň 3: Standardizace.** Postupy jsou zdokumentované a vynucované v celé organizaci. Plné skenování DevSecOps s branami podle rizika se uplatňuje konzistentně, SIEM koreluje události a běží první playbooky SOAR. Reakce na incidenty se nacvičuje stolními cvičeními a revizemi bez obviňování, SLA nápravy podle závažnosti se vynucují se jmenovanými vlastníky a koordinované zveřejňování zranitelností a pravidelný red teaming jsou normou, ne výjimkou.

**Úroveň 4: Řízení.** Provoz se měří a řídí proti základním hodnotám. Střední doba odhalení a reakce, dodržování SLA podle úrovně závažnosti, pokrytí skeny, míry pravých a falešných poplachů detekcí a doba pobytu se sledují na dashboardech a pravidelně revidují. Detekce nesou měřenou přesnost a úplnost namapovanou na MITRE ATT&CK, rozhodnutí o automatizaci jsou podmíněna daty o falešných poplaších, ne nadějí, a metrika, která uteče z mezí, spouští definovanou reakci, místo aby prošla bez povšimnutí.

**Úroveň 5: Orchestrace.** Bezpečnostní provoz se průběžně zlepšuje, je integrovaný napříč organizací a adaptivní. Detekční inženýrství, purple teaming, náprava a revize incidentů napájejí jedinou smyčku, která se přizpůsobuje novým technikám protivníků, jak se objevují. Automatizované playbooky řeší rutinu napříč celým souborem, takže se lidé soustředí na úsudek, bezpečnost se plánuje vedle dodávek a rizik a každý incident a cvičení měřitelně zpevňuje systém, zatímco klíčové metriky dál klesají.

## Náměty k diskusi

1. Které nálezy v pipeline by měly blokovat vydání a které stačí sledovat?
2. Postavit vlastní SOC, použít spravovanou detekci a reakci, nebo to míchat, a proč?
3. Jak zabránit chátrání detekčních pravidel, jak se prostředí vyvíjí?
4. Jak agresivně by se mělo záplatování automatizovat vzhledem k riziku rozbíjejících změn?
5. Jak vypadá ve vaší kultuře skutečně bezobviňující poincidentní revize?
6. Jak měřit, zda red a purple teaming skutečně zlepšují vaši obranu?

## Hlavní poznatky

- Prevence jednou selže; provoz existuje, aby rychle odhalil a zareagoval.
- Zapojte SAST, DAST, SCA, skenování IaC a tajemství do pipeline s branami podle rizika.
- Záplatování prioritizujte podle skutečné zneužitelnosti a kritičnosti aktiv, pod vynucovanými SLA.
- Nacvičujte reakci na incidenty, uchovávejte forenzní důkazy a komunikaci o průniku plánujte předem.
- Pomocí SIEM a SOAR korelujte a automatizujte; s detekcemi zacházejte jako s navrženým, testovaným kódem.
- Obranu ověřujte penetračním testováním, red teamingem a společným purple teamingem.
- Doba pobytu pohání náklady průniku, proto jsou střední doba odhalení a reakce metrikami, na nichž záleží.

## Reference a další četba

- National Institute of Standards and Technology, *SP 800-61: Computer Security Incident Handling Guide*
- National Institute of Standards and Technology, *SP 800-40: Guide to Enterprise Patch Management*
- MITRE, *ATT&CK Framework*
- Anton Chuvakin and others, *Logging and Log Management* / SIEM literature
- Jim Bird, *DevOpsSec: Securing Software through Continuous Delivery*
- Richard Bejtlich, *The Practice of Network Security Monitoring*
- FIRST, *Coordinated Vulnerability Disclosure* guidance and *CVSS* specification
