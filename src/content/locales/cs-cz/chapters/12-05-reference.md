# 12.5 Reference

Tento oddíl shrnuje referenční aparát příručky: převodní tabulku k souboru znalostí SWEBOK, rejstřík norem a rámců citovaných v celé knize a vybranou bibliografii doporučené četby. Zdroje po kapitolách najdete také v oddílu *Reference a další četba* na konci každé kapitoly.

---

# Převodní tabulka SWEBOK

Tato příručka je sladěna se **SWEBOK V4.0** (Software Engineering Body of Knowledge) od IEEE Computer Society. Pokryto je všech 18 oblastí znalostí; tabulka každou mapuje na kapitoly, které ji probírají, a příručka pak jde daleko za SWEBOK do AI, dat, UX, DevOps, udržitelnosti, toku a technologií ve veřejném zájmu.

| Oblast znalostí SWEBOK V4.0 | Hlavní kapitoly |
|---|---|
| 1. Softwarové požadavky | 2.8, 11.1, 5.1 |
| 2. Architektura softwaru | 3.1, 3.2, 3.3 |
| 3. Návrh softwaru | 2.2, 3.1 |
| 4. Konstrukce softwaru | 2.9, 2.1 |
| 5. Testování softwaru | 2.4, 8.5 |
| 6. Provoz v softwarovém inženýrství | 9.1, 9.2, 9.3, 8.1 |
| 7. Údržba softwaru | 3.7, 3.6, 10.4 |
| 8. Správa konfigurace softwaru | 2.10, 2.6, 8.2 |
| 9. Řízení softwarového inženýrství | 10.1, 10.6, 10.2 |
| 10. Proces softwarového inženýrství | 1.4, 10.7, 10.8 |
| 11. Modely a metody softwarového inženýrství | 2.12, 3.1, 2.2 |
| 12. Kvalita softwaru | 2.11, 2.4, 3.1 |
| 13. Bezpečnost softwaru | 4.1, 4.2, 4.3, 4.4 |
| 14. Profesní praxe softwarového inženýra | 10.5, 1.1, 1.3 |
| 15. Ekonomika softwarového inženýrství | 10.10, 10.1, 9.4 |
| 16. Základy výpočetní techniky | 2.13, 3.3, 3.4 |
| 17. Matematické základy | 2.13, 11.3 |
| 18. Inženýrské základy | 2.13, 3.1 |

---

# Normy a rámce

Tato příloha je uspořádaný rejstřík skutečných norem, rámců a předpisů, na něž příručka odkazuje. Je to pomůcka pro orientaci, ne příručka compliance: vždy se řiďte autoritativním zdrojem a tam, kde je to relevantní, se ohledně aktuálního znění a použitelnosti na váš kontext poraďte s kvalifikovaným právníkem nebo auditorem.

Hesla jsou seskupena podle domén. Každé uvádí normu nebo rámec, vydávající orgán, rozsah jednou větou a kapitoly nebo domény, kde je nejrelevantnější. Kde se název běžně zkracuje, je zkratka uvedena. Čísla dokumentů a názvy se uvádějí jen tam, kde jsou dobře ustálené; URL uvedeny nejsou.

## Jak tuto přílohu používat

- **Předpisy** (například GDPR, HIPAA) jsou ve své jurisdikci a sektoru právně závazné. Stanoví povinnosti, nejen dobrou praxi.
- **Normy** (například ISO/IEC 27001, WCAG) jsou formální a často certifikovatelné specifikace. Některé jsou dobrovolné; některé ukládá zákon nebo smlouva.
- **Rámce** (například NIST CSF, NIST AI RMF) jsou strukturované a obvykle dobrovolné pokyny, které přizpůsobujete svému profilu rizik.
- Použitelnost závisí na jurisdikci, sektoru, typech dat a smluvních podmínkách. Mnoho organizací musí splnit několik z nich najednou.

## Bezpečnost a soukromí

| Norma / rámec | Vydavatel | Rozsah (jednou větou) | Hlavní kapitoly / domény |
| --- | --- | --- | --- |
| ISO/IEC 27001 | ISO / IEC | Požadavky na systém řízení bezpečnosti informací (ISMS). | 4.1-4.6 Bezpečnost a compliance |
| ISO/IEC 27002 | ISO / IEC | Pokyny a sada kontrol podporující ISO/IEC 27001. | 4.1-4.4 Bezpečnost |
| ISO/IEC 27017 / 27018 | ISO / IEC | Cloudové bezpečnostní kontroly (27017) a ochrana PII v cloudu (27018). | 4.3 Bezpečnost infrastruktury a cloudu; 4.5 Soukromí |
| NIST Cybersecurity Framework (CSF) | National Institute of Standards and Technology (NIST) | Dobrovolný rámec uspořádaný kolem funkcí Govern, Identify, Protect, Detect, Respond, Recover. | 4.1, 4.4 Základy a provoz bezpečnosti |
| NIST SP 800-53 | National Institute of Standards and Technology (NIST) | Katalog bezpečnostních a soukromoprávních kontrol informačních systémů. | 4.3, 4.6 Bezpečnost cloudu a compliance |
| NIST SP 800-63 | National Institute of Standards and Technology (NIST) | Pokyny pro digitální identitu a míru ujištění autentizace. | 4.2, 4.3 Bezpečnost aplikací a infrastruktury |
| OWASP Top Ten | Open Worldwide Application Security Project | Nejkritičtější bezpečnostní rizika webových aplikací, pravidelně aktualizovaná. | 4.2 Aplikační bezpečnost |
| OWASP ASVS | Open Worldwide Application Security Project | Odstupňované požadavky a testy k ověření bezpečnosti aplikací. | 2.4, 4.2 Testování a aplikační bezpečnost |
| OWASP SAMM | Open Worldwide Application Security Project | Model zralosti pro budování a posuzování programu bezpečnosti softwaru. | 4.1 Základy a kultura bezpečnosti |
| STRIDE | Vzniklo v Microsoftu | Taxonomie modelování hrozeb pro jejich klasifikaci. | 4.2 Aplikační bezpečnost |
| MITRE ATT&CK | MITRE | Znalostní báze taktik a technik protivníků pro detekci a obranu. | 4.4 Bezpečnostní provoz |
| SLSA | Open Source Security Foundation (OpenSSF) | Odstupňovaný rámec integrity a původu softwarového dodavatelského řetězce. | 4.2, 8.1, 10.3 Dodavatelský řetězec a dodávání |
| SBOM (SPDX / CycloneDX) | Linux Foundation (SPDX); OWASP (CycloneDX) | Standardní formáty softwarových kusovníků. | 4.2, 10.3 Aplikační bezpečnost a licencování |
| PCI DSS | PCI Security Standards Council | Bezpečnostní požadavky na zpracování údajů platebních karet. | 4.2, 4.5, 4.6 Bezpečnost, soukromí, compliance |

## Compliance a státní správa

### Spojené státy

| Předpis / rámec | Vydavatel | Rozsah (jednou větou) | Hlavní kapitoly / domény |
| --- | --- | --- | --- |
| HIPAA | Ministerstvo zdravotnictví a sociálních služeb USA | Ochranná opatření pro chráněné zdravotní informace (PHI). | 4.5, 4.6 Soukromí a compliance |
| SOX (Sarbanes-Oxley Act) | Kongres USA / SEC | Požadavky na finanční výkaznictví a vnitřní kontroly veřejně obchodovaných firem. | 4.6, 10.2 Compliance a audit |
| FISMA | Kongres USA | Požadavky na programy informační bezpečnosti federálních úřadů. | 4.3, 4.6 Bezpečnost cloudu a compliance |
| FedRAMP | US General Services Administration / FedRAMP PMO | Standardizovaná bezpečnostní autorizace cloudových služeb pro federální úřady. | 4.3, 4.6 Bezpečnost cloudu a compliance |
| NIST SP 800-171 | National Institute of Standards and Technology (NIST) | Ochrana kontrolovaných neutajovaných informací (CUI) v nefederálních systémech. | 4.6 Compliance (obranný dodavatelský řetězec) |
| CMMC | Ministerstvo obrany USA | Certifikace vyspělosti kybernetické bezpečnosti dodavatelů obrany. | 4.6 Compliance (obrana) |
| FIPS 140-3 | National Institute of Standards and Technology (NIST) | Bezpečnostní požadavky na kryptografické moduly. | 4.3 Bezpečnost infrastruktury a cloudu |
| CCPA / CPRA | Stát Kalifornie | Práva spotřebitelů na soukromí a povinnosti firem v Kalifornii. | 4.5 Soukromí a ochrana dat |

### Evropská unie a Spojené království

| Předpis / norma | Vydavatel | Rozsah (jednou větou) | Hlavní kapitoly / domény |
| --- | --- | --- | --- |
| GDPR | Evropská unie | Komplexní nařízení o zpracování osobních údajů. | 4.5, 4.6 Soukromí a compliance |
| UK GDPR / Data Protection Act 2018 | Spojené království | Režim ochrany údajů Spojeného království po brexitu. | 4.5, 4.6 Soukromí a compliance |
| eIDAS | Evropská unie | Rámec pro elektronickou identifikaci a služby vytvářející důvěru. | 4.2, 4.3 Bezpečnost |
| NIS2 Directive | Evropská unie | Povinnosti kybernetické bezpečnosti pro základní a důležité subjekty. | 4.4, 4.6 Bezpečnostní provoz a compliance |
| DORA (Digital Operational Resilience Act) | Evropská unie | Požadavky na provozní odolnost finančního sektoru. | 9.1, 10.2 Spolehlivost a audit |
| EU AI Act | Evropská unie | Regulace systémů AI založená na riziku (viz správu AI níže). | 6.1, 6.5 Strategie AI a odpovědná AI |

## Přístupnost

| Norma | Vydavatel | Rozsah (jednou větou) | Hlavní kapitoly / domény |
| --- | --- | --- | --- |
| WCAG (2.1 / 2.2) | World Wide Web Consortium (W3C) | Pokyny pro přístupný webový obsah s úrovněmi shody A/AA/AAA. | 5.3 Přístupnost; 5.1 až 5.6 UX a frontend |
| WAI-ARIA | World Wide Web Consortium (W3C) | Role, stavy a vlastnosti pro přístupné bohaté internetové aplikace. | 5.3, 5.6 Přístupnost a frontend |
| Section 508 | US Access Board / federální právo USA | Požadavky na přístupnost federálních ICT v USA, sladěné s WCAG. | 5.3 Přístupnost (vláda USA) |
| EN 301 549 | ETSI / CEN / CENELEC | Evropské požadavky na přístupnost při nákupu ICT, sladěné s WCAG. | 5.3 Přístupnost (veřejný sektor EU) |
| ADA (Americans with Disabilities Act) | Kongres USA | Zákon o občanských právech zakazující diskriminaci pro postižení, uplatňovaný i na digitální služby. | 5.3 Přístupnost |
| ISO/IEC 40500 | ISO / IEC | Mezinárodní převzetí WCAG 2.0 jako formální normy. | 5.3 Přístupnost |

## Správa AI

| Rámec / předpis | Vydavatel | Rozsah (jednou větou) | Hlavní kapitoly / domény |
| --- | --- | --- | --- |
| NIST AI Risk Management Framework (AI RMF) | National Institute of Standards and Technology (NIST) | Dobrovolný rámec pro řízení, mapování, měření a správu rizik AI. | 6.1, 6.5 Strategie AI a odpovědná AI |
| ISO/IEC 42001 | ISO / IEC | Požadavky na systém řízení umělé inteligence (AIMS). | 6.1, 6.5 Správa AI |
| ISO/IEC 23894 | ISO / IEC | Pokyny pro řízení rizik specifických pro AI. | 6.5 Odpovědná a důvěryhodná AI |
| EU AI Act | Evropská unie | Zákonné povinnosti odstupňované podle rizika pro poskytovatele a nasazovatele systémů AI. | 6.1, 6.3, 6.5 Aplikace AI a správa |
| Zásady OECD pro AI | Organizace pro hospodářskou spolupráci a rozvoj (OECD) | Zásady důvěryhodné AI založené na hodnotách, s vlivem na politiky. | 6.5, 10.5 Odpovědná AI a etika |

## Kvalita a proces

| Norma / rámec | Vydavatel | Rozsah (jednou větou) | Hlavní kapitoly / domény |
| --- | --- | --- | --- |
| ISO/IEC 25010 | ISO / IEC | Model kvality softwarového produktu (funkční vhodnost, spolehlivost, bezpečnost atd.). | 2.2, 2.4 Návrh a testování |
| ISO/IEC/IEEE 12207 | ISO / IEC / IEEE | Procesy životního cyklu softwaru. | 1.4, 10.1 Způsoby práce a řízení programů |
| ISO 9001 | ISO | Požadavky na obecný systém řízení kvality. | 10.2 Rizika, audit a ujištění |
| CMMI | ISACA / CMMI Institute | Model zralosti pro způsobilost a zlepšování procesů. | 10.1, 10.2 Řízení programů a ujištění |
| Metriky DORA | DevOps Research and Assessment (Google Cloud) | Čtyři klíčové metriky výkonu dodávání pro softwarové týmy. | 8.1, 8.4, 9.1 Dodávání, platforma, spolehlivost |
| Rámec SPACE | Výzkumníci Microsoftu a GitHubu | Vícerozměrný model měření produktivity vývojářů. | 1.3, 8.4 Růst a vývojářská zkušenost |
| ITIL | AXELOS / PeopleCert | Rámec praxí řízení IT služeb. | 9.1, 9.3 Spolehlivost a řízení incidentů |

## Architektura

| Norma / rámec | Vydavatel | Rozsah (jednou větou) | Hlavní kapitoly / domény |
| --- | --- | --- | --- |
| ISO/IEC/IEEE 42010 | ISO / IEC / IEEE | Norma pro popis architektury a pohledy. | 2.7, 3.1 Dokumentace a základy architektury |
| TOGAF | The Open Group | Rámec a metoda vývoje podnikové architektury. | 3.1, 10.1 Architektura a řízení portfolia |
| C4 model | Komunita (Simon Brown) | Čtyřúrovňový přístup k vizualizaci softwarové architektury. | 2.7, 3.1 Dokumentace a architektura |
| arc42 | Komunita (Starke / Hruschka) | Šablona pro strukturování dokumentace architektury. | 2.7, 3.1 Dokumentace a architektura |
| ADRs | Komunitní praxe | Lehké záznamy významných architektonických rozhodnutí. | 1.5, 2.7, 3.1 Rozhodování a dokumentace |

## Cloud a DevOps

| Norma / rámec | Vydavatel | Rozsah (jednou větou) | Hlavní kapitoly / domény |
| --- | --- | --- | --- |
| CIS Benchmarks | Centre for Internet Security | Konsenzuální základní bezpečné konfigurace systémů a cloudu. | 4.3, 8.2 Bezpečnost infrastruktury a IaC |
| Ekosystém a projekty CNCF | Cloud Native Computing Foundation | Ekosystém a standardy pro cloud-native výpočty (např. Kubernetes). | 8.3 Kontejnery a cloud-native |
| OCI (Open Container Initiative) | Open Container Initiative (Linux Foundation) | Otevřené standardy formátů obrazů kontejnerů a běhového prostředí. | 8.3 Kontejnery a cloud-native |
| OpenTelemetry | Cloud Native Computing Foundation | Na dodavateli nezávislý standard telemetrie (trasy, metriky, logy). | 9.2 Observabilita a sledování |
| Open Policy Agent (OPA) | Cloud Native Computing Foundation | Obecný engine politik pro politiku jako kód. | 4.6, 8.2, 8.3 Compliance, IaC, orchestrace |
| Praxe SRE | Google (široce převzato) | Přístup k provozu spolehlivých služeb založený na SLI, SLO a rozpočtu chyb. | 9.1 Site reliability engineering |
| FinOps Framework | FinOps Foundation | Praxe finančního řízení cloudu a odpovědnosti za náklady. | 9.4 Náklady, udržitelnost, zelený software |

## Data

| Norma / rámec | Vydavatel | Rozsah (jednou větou) | Hlavní kapitoly / domény |
| --- | --- | --- | --- |
| DAMA-DMBOK | DAMA International | Soubor znalostí uspořádávající disciplíny správy dat. | 7.1 Datová strategie a správa dat |
| ISO/IEC 38505 | ISO / IEC | Správa dat jako aktiva organizace. | 7.1 Správa dat |
| ISO 8000 | ISO | Normy kvality dat a kmenových dat. | 7.1, 7.2 Správa a inženýrství dat |
| Data mesh | Komunita (Zhamak Dehghani) | Decentralizovaný doménově orientovaný přístup k datům jako produktu. | 7.1, 7.2 Datová strategie a inženýrství |
| DCAM | EDM Council | Model posouzení způsobilosti správy dat. | 7.1 Datová strategie a správa dat |

## Poznámky k rozsahu a změnám

Normy a předpisy se vyvíjejí. Čísla verzí (například WCAG 2.1 versus 2.2 nebo roky revizí ISO) a katalogy kontrol se v čase mění a nové zákony (například odvětvové předpisy o AI a odolnosti) stále vznikají. Tuto přílohu berte jako výchozí mapu: než se o některé heslo opřete v rozhodnutí o compliance nebo nákupu, ověřte aktuální verzi, jurisdikci a použitelnost. Kde se kapitoly příručky a tato příloha liší v podrobnostech, vždy rozhoduje autoritativní zdrojový dokument.

---

# Doporučená četba

Tato příloha je vybraný anotovaný seznam četby pokrývající všechny domény příručky. Upřednostňuje díla, která utvářela praxi ve velkém: uznávanou klasiku, důkladné reference a normy a zprávy, podle nichž se měří velké, podnikové a státní týmy.

Každé heslo uvádí název a autory a jednu větu o tom, proč na díle záleží. Seznam je uspořádán podle deseti částí knihy. Čtěte výběrově: vyberte dvě nebo tři díla nejblíž své současné bolesti, ne celou polici. Kde dílo zasahuje do více domén, je umístěno tam, kde je nejužitečnější; mnohá patří do několika částí.

Poznámka k normám: orgány jako NIST, OWASP, W3C/WCAG, ISO a program DORA vydávají živé dokumenty, které se pravidelně revidují. Citujte a čtěte aktuální verzi; anotace níže popisují jejich trvalý účel.

## Základy: kultura, lidé a proces

- **Accelerate: The Science of Lean Software and DevOps**. Nicole Forsgren, Jez Humble, Gene Kim. Výzkumný základ ukazující, že výkon dodávání předpovídá výkon organizace, a definující metriky (dnes zvané DORA), jimiž se měří.
- **The Phoenix Project**. Gene Kim, Kevin Behr, George Spafford. Obchodní román, díky němuž jsou tok, rozpracovaná práce a „tři cesty“ DevOps intuitivní pro vedoucí i skeptiky.
- **Team Topologies: Organising Business and Technology Teams for Fast Flow**. Matthew Skelton and Manuel Pais. Praktický slovník (týmy sladěné s hodnotovým tokem, platformní, podpůrné a týmy složitých subsystémů) pro navrhování organizací, které vytvářejí dobrý software.
- **An Elegant Puzzle: Systems of Engineering Management**. Will Larson. V praxi ověřené rámce pro dimenzování týmů, řízení růstu organizace a opakovaná rozhodnutí inženýrského vedení.
- **Staff Engineer: Leadership Beyond the Management Track**. Will Larson. Definuje archetypy úrovně staff-plus a dráhu technického vedení pro ty, kdo chtějí mít dopad, aniž by se stali manažery.
- **The Manager's Path**. Camille Fournier. Průvodce po fázích od technického vedoucího po vedení firmy, který ukotvuje kariérní žebříčky a přechod do managementu.
- **The Staff Engineer's Path**. Tanya Reilly. Doplněk literatury o úrovni staff-plus zaměřený na každodenní práci technického vedení, vlivu a řízení bez formální pravomoci.
- **Peopleware: Productive Projects and Teams**. Tom DeMarco and Timothy Lister. Trvalý argument, že ústřední problémy softwaru jsou sociologické, ne technické.
- **The Mythical Man-Month**. Frederick P. Brooks Jr. Původ Brooksova zákona a rozlišení podstatné a nahodilé složitosti, které dodnes řídí obsazování a plánování.
- **The Fearless Organisation: Creating Psychological Safety in the Workplace**. Amy C. Edmondson. Výzkumný základ bezvinné kultury a bezpečí, díky němuž je učení ze selhání možné.
- **Thinking, Fast and Slow**. Daniel Kahneman. Zásadní popis kognitivních zkreslení, nezbytný pro strukturované pohovory, kalibraci a poctivé rozhodování.

## Řemeslo programování a kvalita kódu

- **The Pragmatic Programmer: Your Journey to Mastery**. Andrew Hunt and David Thomas. Základní katalog profesních návyků (DRY, ortogonalita, stopovací střely), který určuje, co znamená řemeslná zručnost.
- **Refactoring: Improving the Design of Existing Code**. Martin Fowler. Kanonický katalog transformací zachovávajících chování a disciplína průběžného zlepšování kódu podpořeného testy.
- **Clean Code: A Handbook of Agile Software Craftsmanship**. Robert C. Martin. Široce používaný (a diskutovaný) standard pojmenování, funkcí a čitelnosti, který utváří očekávání mnoha týmů při recenzích.
- **Code Complete**. Steve McConnell. Obsáhlá příručka konstrukčních praxí opřená o doklady, která zůstává důkladným základem kvality programování.
- **Test-Driven Development: By Example**. Kent Beck. Původní praktický úvod do cyklu red-green-refactor a návrhu začínajícího testem.
- **Working Effectively with Legacy Code**. Michael Feathers. Zásadní sada nástrojů pro přidávání testů ke kódu, který je nemá, a jeho bezpečnou změnu, nepostradatelná u dlouhověkých systémů.
- **Growing Object-Oriented Software, Guided by Tests**. Steve Freeman and Nat Pryce. Propracovaná ukázka TDD zvenčí dovnitř, mockování a vývoje návrhu prostřednictvím testů.
- **A Philosophy of Software Design**. John Ousterhout. Ostré a vyhraněné pojednání o složitosti, hlubokých modulech a skrývání informací, které produktivně zpochybňuje některá dogmata „čistého kódu“.

## Architektura a systémy

- **Designing Data-Intensive Applications**. Martin Kleppmann. Nejlepší moderní reference o kompromisech úložišť, replikace, rozdělování, konzistence a zpracování proudů ve velkém.
- **Fundamentals of Software Architecture: An Engineering Approach**. Mark Richards and Neal Ford. Široký aktuální přehled architektonických stylů, charakteristik a role a rozhodování architekta.
- **Software Architecture: The Hard Parts**. Neal Ford, Mark Richards, Pramod Sadalage, Zhamak Dehghani. Pojednání zaměřené na rozhodování o kompromisech distribuované architektury, granularitě služeb a vlastnictví dat.
- **Building Evolutionary Architectures**. Neal Ford, Rebecca Parsons, Patrick Kua. Zavádí fitness funkce a architekturu navrženou k bezpečné změně v čase.
- **Domain-Driven Design: Tackling Complexity in the Heart of Software**. Eric Evans. Původ ohraničených kontextů, všudypřítomného jazyka a agregátů: slovník moderního návrhu služeb.
- **Building Microservices: Designing Fine-Grained Systems**. Sam Newman. Reference pro dekompozici, hranice služeb, nasazení a organizační dopady mikroslužeb.
- **Monolith to Microservices**. Sam Newman. Katalog vzorů pro postupnou dekompozici, například strangler fig a branch by abstraction, bez riskantního přepisu velkým třeskem.
- **Patterns of Enterprise Application Architecture**. Martin Fowler. Reference pojmenovaných vzorů (repository, unit of work a další), která dala podnikovým systémům společný jazyk.
- **Enterprise Integration Patterns**. Gregor Hohpe and Bobby Woolf. Zásadní katalog vzorů zasílání zpráv, které stojí za událostmi řízenými a asynchronními architekturami.
- **Release It! Design and Deploy Production-Ready Software**. Michael T. Nygard. Zdroj circuit breakeru, přepážky a dalších vzorů stability pro systémy, které přežijí skutečnou produkci.
- **Design Patterns: Elements of Reusable Object-Oriented Software**. Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides ("Gang of Four"). Historicky rozhodující katalog objektově orientovaných vzorů a sdílený slovník návrhu.

## Bezpečnost, soukromí a důvěra

- **Threat Modelling: Designing for Security**. Adam Shostack. Praktický a obsáhlý průvodce STRIDE a strukturovaným modelováním hrozeb jako běžnou inženýrskou praxí.
- **Security Engineering: A Guide to Building Dependable Distributed Systems**. Ross Anderson. Encyklopedická reference o tom, jak skutečné systémy selhávají a jak stavět takové, které odolají útoku.
- **The Tangled Web: A Guide to Securing Modern Web Applications**. Michal Zalewski. Důkladná prohlídka bezpečnostního modelu prohlížeče a jemných způsobů, jimiž webové platformy zrazují naivní předpoklady.
- **Cryptography Engineering**. Niels Ferguson, Bruce Schneier, Tadayoshi Kohno. Praktikův průvodce správným používáním kryptografie a vyhýbáním se běžným nebezpečným chybám.
- **Building Secure and Reliable Systems**. Heather Adkins et al. (Google). Syntéza Googlu o bezpečnosti a spolehlivosti jako provázaných vlastnostech navržených od začátku.
- **Zero Trust Networks**. Evan Gilman and Doug Barth. Srozumitelné pojednání o zásadách a mechanice síťové architektury „nikdy nevěř, vždy ověřuj“.
- **OWASP Top 10**. OWASP Foundation. Konsenzuální základ nejkritičtějších bezpečnostních rizik webových aplikací, na nějž po celém světě odkazují politiky a audity.
- **OWASP Application Security Verification Standard (ASVS)**. OWASP Foundation. Odstupňovaný a testovatelný seznam bezpečnostních požadavků vhodný do smluv a akceptačních kritérií.
- **NIST SP 800-53: Security and Privacy Controls for Information Systems and Organisations**. NIST. Katalog kontrol v srdci federální bezpečnosti USA a základ autorizací FedRAMP a FISMA.
- **NIST Cybersecurity Framework (CSF)**. NIST. Široce přijatá struktura identify, protect, detect, respond, recover pro uspořádání bezpečnostního programu.
- **NIST SP 800-207: Zero Trust Architecture**. NIST. Referenční definice a referenční architektury, které ukotvují většinu podnikových a státních programů zero-trust.

## UX, UI a produktový design

- **The Design of Everyday Things**. Don Norman. Základní text o afordancích, signifikátorech, zpětné vazbě a návrhu zaměřeném na člověka, který platí daleko za hranicemi fyzických předmětů.
- **Don't Make Me Think, Revisited**. Steve Krug. Stručný a trvalý argument pro samozřejmou použitelnost a hodnotu levného a častého testování použitelnosti.
- **About Face: The Essentials of Interaction Design**. Alan Cooper, Robert Reimann, David Cronin. Obsáhlá reference o návrhu interakcí, personách a návrhu řízeném cíli.
- **Design Systems: A Practical Guide**. Alla Kholmatova. Věcný popis stavby konzistentních znovupoužitelných systémů komponent a sdíleného jazyka za nimi.
- **Refactoring UI**. Adam Wathan and Steve Schoger. Praktický průvodce vizuálním doladěním založený na příkladech pro inženýry, kteří navrhují rozhraní bez formálního vzdělání.
- **Letting Go of the Words: Writing Web Content that Works**. Ginny Redish. Zásadní průvodce návrhem obsahu ve srozumitelném jazyce zaměřeném na úlohy.
- **Inclusive Design Patterns / Accessibility for Everyone**. Heydon Pickering; Laura Kalbag. Praktičtí průvodci stavbou rozhraní, která fungují pro celou šíři lidských schopností.
- **A Web for Everyone: Designing Accessible User Experiences**. Sarah Horton and Whitney Quesenbery. Zásadami vedený most mezi standardy přístupnosti a dobrou uživatelskou zkušeností.
- **Web Content Accessibility Guidelines (WCAG) 2.2**. W3C. Mezinárodně citovaný standard (vnímatelný, ovladatelný, srozumitelný, robustní), o nějž se opírá většina zákonů o přístupnosti.
- **U.S. Web Design System (USWDS)**. U.S. government. Funkční příklad přístupného design systému založeného na standardech a postaveného pro veřejné služby ve velkém.

## Umělá inteligence a strojové učení

- **Designing Machine Learning Systems**. Chip Huyen. Přední praktický průvodce stavbou produkčních systémů ML od začátku do konce: data, příznaky, nasazení a sledování.
- **Reliable Machine Learning: Applying SRE Principles to ML in Production**. Cathy Chen et al. Rozšiřuje disciplínu SRE (SLO, sledování, reakci na incidenty) na systémy strojového učení.
- **Deep Learning**. Ian Goodfellow, Yoshua Bengio, Aaron Courville. Standardní akademická reference teorie a metod moderních neuronových sítí.
- **AI Engineering: Building Applications with Foundation Models**. Chip Huyen. Aktuální průvodce navrhováním, hodnocením a provozem aplikací postavených na velkých základových modelech.
- **Weapons of Maths Destruction**. Cathy O'Neil. Živý argument pro algoritmickou odpovědnost a o skutečných škodách nezkoumaných modelů, nezbytný pro AI ve veřejném sektoru.
- **Interpretable Machine Learning**. Christoph Molnar. Obsáhlá a volně dostupná reference o metodách vysvětlitelnosti modelů a jejich předpovědí.
- **NIST AI Risk Management Framework (AI RMF 1.0)**. NIST. Referenční rámec pro řízení, mapování, měření a správu rizik AI, stále častěji citovaný v politikách a zakázkách.

## Data, analytika a poznatky

- **The Data Warehouse Toolkit: The Definitive Guide to Dimensional Modelling**. Ralph Kimball and Margy Ross. Kanonická reference o hvězdicových schématech a dimenzionálním modelování pro analytiku.
- **Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing**. Ron Kohavi, Diane Tang, Ya Xu. Autoritativní průvodce prováděním experimentů, které ve velkém dávají spolehlivé a použitelné výsledky.
- **Fundamentals of Data Engineering**. Joe Reis and Matt Housley. Na dodavateli nezávislá mapa moderního životního cyklu dat a inženýrských praxí za ním.
- **Data Mesh: Delivering Data-Driven Value at Scale**. Zhamak Dehghani. Zakládající text doménově orientovaného a produktového přístupu k organizaci dat ve velkém.
- **Storytelling with Data**. Cole Nussbaumer Knaflic. Praktický průvodce poctivou a jasnou vizualizací dat a sdělováním poznatků rozhodujícím.
- **The Visual Display of Quantitative Information**. Edward R. Tufte. Základní dílo o grafické integritě, poměru dat a inkoustu a etice poctivého zobrazování dat.
- **DAMA-DMBOK: Data Management Body of Knowledge**. DAMA International. Obsáhlý referenční rámec pro správu dat, správcovství, kvalitu a katalogizaci.
- **The Book of Why**. Judea Pearl and Dana Mackenzie. Čtivý úvod do kauzální inference, zásadní pro přechod od korelace k obhajitelným rozhodnutím.

## Automatizace, DevOps a platformní inženýrství

- **The DevOps Handbook**. Gene Kim, Jez Humble, Patrick Debois, John Willis. Obsáhlá příručka, která překládá „tři cesty“ do konkrétních praxí toku, zpětné vazby a průběžného učení.
- **Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation**. Jez Humble and David Farley. Základní text o nasazovacích pipeline, automatizaci a bezpečném a častém vydávání softwaru.
- **Infrastructure as Code: Managing Servers in the Cloud**. Kief Morris. Reference o zacházení s infrastrukturou jako se softwarem: moduly, testování, neměnnost a odchylky.
- **Team Topologies**. Matthew Skelton and Manuel Pais. (Viz Základy.) Nezbytné i zde pro utváření platformních týmů a vývojářské zkušenosti, kterou poskytují.
- **Kubernetes Patterns**. Bilgin Ibryam and Roland Huß. Katalog znovupoužitelných vzorů pro návrh cloud-native aplikací na Kubernetes.
- **Software Engineering at Google**. Titus Winters, Tom Manshreck, Hyrum Wright. Jak se inženýrské praxe jako testování, recenze, nástroje a správa závislostí škálují na desetitisíce inženýrů po desetiletí.
- **The Twelve-Factor App**. Adam Wiggins (Heroku). Stručný a vlivný manifest stavby přenositelných, škálovatelných cloud-native služeb.
- **DORA State of DevOps Report**. DORA / Google Cloud (annual). Průběžný výzkumný program za čtyřmi klíčovými metrikami dodávání a schopnostmi, které ženou výkon.

## Provoz, spolehlivost a observabilita

- **Site Reliability Engineering: How Google Runs Production Systems**. Betsy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy (eds.). Základní text definující SLI, SLO, rozpočty chyb a disciplínu inženýrství spolehlivosti.
- **The Site Reliability Workbook**. Betsy Beyer et al. (eds.). Praktický doprovodný svazek s příklady, propracovanými SLO a návodem k zavádění.
- **Observability Engineering**. Charity Majors, Liz Fong-Jones, George Miranda. Moderní definice observability, dat s vysokou kardinalitou a ladění neznámých neznámých v produkci.
- **Implementing Service Level Objectives**. Alex Hidalgo. Důkladný praktický průvodce návrhem, měřením a dobrým používáním SLO a rozpočtů chyb.
- **Release It!**. Michael T. Nygard. (Viz Architektura a systémy.) Základní i zde pro vzory produkční stability a provoz odolných systémů.
- **The Art of Capacity Planning**. Arun Kejariwal and John Allspaw. Přístup k předpovídání poptávky a plánování kapacity rostoucích systémů založený na datech.
- **Chaos Engineering: System Resiliency in Practice**. Casey Rosenthal and Nora Jones. Zásadní pojednání o záměrném vnášení selhání za účelem důvěry v odolnost systému.
- **Google SRE Book, Chapter on Postmortems**. Google. Široce napodobovaný model bezvinných postmortemů a učení z incidentů.

## Podniky, státní správa a veřejný zájem

- **Working in Public: The Making and Maintenance of Open Source Software**. Nadia Eghbal. Zásadní studie o tom, jak se open source skutečně udržuje, a o zátěži správců stojící za závislostmi, na něž podniky spoléhají.
- **Recoding America: Why Government Is Failing in the Digital Age and How We Can Do Better**. Jennifer Pahlka. Střízlivý popis toho, proč technologie veřejného sektoru selhávají a jak to může napravit reforma zaměřená na dodávání.
- **Digital Transformation at Scale: Why the Strategy Is Delivery**. Andrew Greenway et al. Poučení z britské Government Digital Service o proměně veřejných služeb dodáváním, ne plánováním.
- **Project to Product**. Mik Kersten. Flow Framework pro posun velkých podniků od financování po projektech k trvalým produktovým hodnotovým tokům.
- **Escaping the Build Trap**. Melissa Perri. Jak si organizace pletou výstup s výsledkem a jak to napravuje produktové řízení, s přímým významem pro správu portfolia a programů.
- **U.S. Digital Services Playbook**. U.S. Digital Service. Stručná sada postupů pro dodávání účinných digitálních služeb státu zaměřených na uživatele.
- **GOV.UK Service Manual and Service Standard**. UK Government Digital Service. Funkční zveřejněný standard stavby dobrých veřejných služeb, široce napodobovaný jinými vládami.
- **NIST SP 800-37: Risk Management Framework**. NIST. Procesní rámec za autorizací k provozu (ATO) a průběžným sledováním ve federálních systémech USA.
- **The FinOps Foundation Framework**. FinOps Foundation. Referenční model viditelnosti, optimalizace a odpovědnosti za náklady cloudu napříč financemi a inženýrstvím.

## Jak seznam používat

- **Začněte svou bolestí.** Jsou-li nasazení pomalá a děsivá, přečtěte si dřív než cokoli jiného *Accelerate*, *Continuous Delivery* a zprávy *DORA*.
- **Čtěte pro desetiletí, ne pro sprint.** Dejte přednost dílům vysvětlujícím trvalé zásady před těmi vázanými na konkrétní verzi nástroje.
- **Ověřujte aktuální vydání norem.** NIST, OWASP, WCAG, ISO a DORA své publikace revidují; vždy pracujte s posledním vydáním a ve vlastních politikách uvádějte verzi.
- **Budujte sdílenou polici.** Lidé v týmu, kteří společně přečetli dvě nebo tři z těchto knih, se méně přou a rozhodují rychleji, protože sdílejí slovník a soubor opěrných bodů.
- **Viz též kapitolu 12.5** s úplným rejstříkem referenčních norem a rámců a **kapitolu 12.6** o tom, v jakém pořadí zavádět praxe, které tato díla popisují.
