# 12.5 Viited

See jaotis koondab juhendi viiteaparaadi: ristviite SWEBOK teadmistekogumikuga, kogu juhendis viidatud standardite ja raamistike indeksi ning soovitatud lugemise kureeritud bibliograafia. Peatükipõhised allikad on ka iga peatüki lõpus jaotises *Viited ja lisalugemine*.

---

# SWEBOK-i ristviide

See juhend on joondatud IEEE Computer Society **SWEBOK V4.0** (Software Engineering Body of Knowledge) teadmistekogumikuga. Kõik 18 teadmusvaldkonda on kaetud; tabel kaardistab igaühe peatükkidele, mis seda käsitlevad, ning juhend läheb SWEBOK-ist kaugele kaugemale tehisintellekti, andmete, UX-i, DevOps-i, jätkusuutlikkuse, voo ja avaliku huvi tehnoloogia valdkondadesse.

| SWEBOK V4.0 teadmusvaldkond | Põhipeatükid |
|---|---|
| 1. Tarkvaranõuded | 2.8, 11.1, 5.1 |
| 2. Tarkvaraarhitektuur | 3.1, 3.2, 3.3 |
| 3. Tarkvara disain | 2.2, 3.1 |
| 4. Tarkvara ehitamine | 2.9, 2.1 |
| 5. Tarkvara testimine | 2.4, 8.5 |
| 6. Tarkvarainseneeria operatsioonid | 9.1, 9.2, 9.3, 8.1 |
| 7. Tarkvara hooldus | 3.7, 3.6, 10.4 |
| 8. Tarkvara konfiguratsioonihaldus | 2.10, 2.6, 8.2 |
| 9. Tarkvarainseneeria juhtimine | 10.1, 10.6, 10.2 |
| 10. Tarkvarainseneeria protsess | 1.4, 10.7, 10.8 |
| 11. Tarkvarainseneeria mudelid ja meetodid | 2.12, 3.1, 2.2 |
| 12. Tarkvara kvaliteet | 2.11, 2.4, 3.1 |
| 13. Tarkvara turvalisus | 4.1, 4.2, 4.3, 4.4 |
| 14. Tarkvarainseneeria professionaalne praktika | 10.5, 1.1, 1.3 |
| 15. Tarkvarainseneeria majandus | 10.10, 10.1, 9.4 |
| 16. Arvutiteaduse alused | 2.13, 3.3, 3.4 |
| 17. Matemaatilised alused | 2.13, 11.3 |
| 18. Inseneeria alused | 2.13, 3.1 |

---

# Standardid ja raamistikud

See lisa on korraldatud indeks päris standarditest, raamistikest ja regulatsioonidest, millele kogu juhendis viidatakse. See on navigeerimisabi, mitte vastavuskäsiraamat: konsulteerige alati autoriteetse allikaga ja, kus asjakohane, kvalifitseeritud õigus- või auditinõustajaga kehtiva teksti ja teie kontekstile kohaldatavuse osas.

Kirjed on rühmitatud valdkonna järgi. Igaüks nimetab standardi või raamistiku, selle väljaandja, ühe rea skoobi ja peatükid või valdkonnad, kus see on kõige asjakohasem. Kus nimi on tavaliselt lühendatud, on lühend näidatud. Dokumendinumbrid ja pealkirjad on antud ainult seal, kus need on hästi väljakujunenud; URL-e ei ole lisatud.

## Kuidas seda lisa kasutada

- **Regulatsioonid** (näiteks GDPR, HIPAA) on õiguslikult siduvad oma jurisdiktsioonis ja sektoris. Need kehtestavad kohustusi, mitte ainult head praktikat.
- **Standardid** (näiteks ISO/IEC 27001, WCAG) on ametlikud, sageli sertifitseeritavad spetsifikatsioonid. Mõned on vabatahtlikud; mõned on seaduse või lepinguga kohustuslikud.
- **Raamistikud** (näiteks NIST CSF, NIST AI RMF) on struktureeritud, tavaliselt vabatahtlikud juhised, mida kohandate oma riskiprofiilile.
- Kohaldatavus sõltub jurisdiktsioonist, sektorist, andmetüüpidest ja lepingutingimustest. Paljud organisatsioonid peavad täitma mitut neist korraga.

## Turvalisus ja privaatsus

| Standard / raamistik | Väljaandja | Skoop (üks rida) | Põhipeatükid / valdkonnad |
| --- | --- | --- | --- |
| ISO/IEC 27001 | ISO / IEC | Nõuded infoturbehaldussüsteemile (ISMS). | 4.1–4.6 Turvalisus ja vastavus |
| ISO/IEC 27002 | ISO / IEC | Juhised ja kontrollikomplekt, mis toetab ISO/IEC 27001. | 4.1–4.4 Turvalisus |
| ISO/IEC 27017 / 27018 | ISO / IEC | Pilvespetsiifilised turvakontrollid (27017) ja PII kaitse pilves (27018). | 4.3 Infrastruktuuri ja pilve turvalisus; 4.5 Privaatsus |
| NIST Cybersecurity Framework (CSF) | National Institute of Standards and Technology | Vabatahtlik raamistik, mis on korraldatud funktsioonide Govern, Identify, Protect, Detect, Respond, Recover ümber. | 4.1, 4.4 Turvalisuse alused ja operatsioonid |
| NIST SP 800-53 | National Institute of Standards and Technology | Infosüsteemide turva- ja privaatsuskontrollide kataloog. | 4.3, 4.6 Pilve turvalisus ja vastavus |
| NIST SP 800-63 | National Institute of Standards and Technology | Digitaalse identiteedi ja autentimise kindluse juhised. | 4.2, 4.3 Rakenduse ja infrastruktuuri turvalisus |
| OWASP Top Ten | Open Worldwide Application Security Project | Kõige kriitilisemad veebirakenduste turvariskid, uuendatakse perioodiliselt. | 4.2 Rakenduse turvalisus |
| OWASP ASVS | Open Worldwide Application Security Project | Astmelised nõuded ja testid rakenduse turvalisuse verifitseerimiseks. | 2.4, 4.2 Testimine ja rakenduse turvalisus |
| OWASP SAMM | Open Worldwide Application Security Project | Küpsusmudel tarkvaraturbe programmi ehitamiseks ja hindamiseks. | 4.1 Turvalisuse alused ja kultuur |
| STRIDE | Pärit Microsoftist | Ohumodelleerimise taksonoomia ohtude klassifitseerimiseks. | 4.2 Rakenduse turvalisus |
| MITRE ATT&CK | MITRE | Vastaste taktikate ja tehnikate teadmistebaas tuvastuseks ja kaitseks. | 4.4 Turvaoperatsioonid |
| SLSA | Open Source Security Foundation (OpenSSF) | Astmeline raamistik tarkvara tarneahela terviklikkuse ja päritolu jaoks. | 4.2, 8.1, 10.3 Tarneahel ja tarne |
| SBOM (SPDX / CycloneDX) | Linux Foundation (SPDX); OWASP (CycloneDX) | Standardvormingud tarkvara komponentide nimekirjade jaoks. | 4.2, 10.3 Rakenduse turvalisus ja litsentsimine |
| PCI DSS | PCI Security Standards Council | Turvanõuded maksekaardiandmete käsitlemiseks. | 4.2, 4.5, 4.6 Turvalisus, privaatsus, vastavus |

## Vastavus ja valitsus

### Ameerika Ühendriigid

| Regulatsioon / raamistik | Väljaandja | Skoop (üks rida) | Põhipeatükid / valdkonnad |
| --- | --- | --- | --- |
| HIPAA | USA tervishoiu- ja inimteenuste ministeerium | Kaitstud terviseteabe (PHI) kaitsemeetmed. | 4.5, 4.6 Privaatsus ja vastavus |
| SOX (Sarbanes-Oxley Act) | USA Kongress / SEC | Finantsaruandluse ja sisekontrolli nõuded avalikele ettevõtetele. | 4.6, 10.2 Vastavus ja audit |
| FISMA | USA Kongress | Infoturbeprogrammi nõuded föderaalasutustele. | 4.3, 4.6 Pilve turvalisus ja vastavus |
| FedRAMP | USA üldteenuste amet / FedRAMP PMO | Standardiseeritud turvavolitus föderaalasutuste kasutatavatele pilveteenustele. | 4.3, 4.6 Pilve turvalisus ja vastavus |
| NIST SP 800-171 | National Institute of Standards and Technology | Kontrollitud salastamata teabe (CUI) kaitse mitte-föderaalsetes süsteemides. | 4.6 Vastavus (kaitse tarneahel) |
| CMMC | USA kaitseministeerium | Kaitsetöövõtjate küberturbe küpsuse sertifitseerimine. | 4.6 Vastavus (kaitse) |
| FIPS 140-3 | National Institute of Standards and Technology | Turvanõuded krüptomoodulitele. | 4.3 Infrastruktuuri ja pilve turvalisus |
| CCPA / CPRA | California osariik | Tarbija privaatsusõigused ja ettevõtete kohustused Californias. | 4.5 Privaatsus ja andmekaitse |

### Euroopa Liit ja Ühendkuningriik

| Regulatsioon / standard | Väljaandja | Skoop (üks rida) | Põhipeatükid / valdkonnad |
| --- | --- | --- | --- |
| GDPR | Euroopa Liit | Põhjalik määrus isikuandmete töötlemise kohta. | 4.5, 4.6 Privaatsus ja vastavus |
| UK GDPR / Data Protection Act 2018 | Ühendkuningriik | Ühendkuningriigi Brexiti-järgne andmekaitserežiim. | 4.5, 4.6 Privaatsus ja vastavus |
| eIDAS | Euroopa Liit | Raamistik elektrooniliseks tuvastamiseks ja usaldusteenusteks. | 4.2, 4.3 Turvalisus |
| NIS2 direktiiv | Euroopa Liit | Küberturbe kohustused oluliste ja tähtsate üksuste jaoks. | 4.4, 4.6 Turvaoperatsioonid ja vastavus |
| DORA (Digital Operational Resilience Act) | Euroopa Liit | Operatiivse vastupidavuse nõuded finantssektorile. | 9.1, 10.2 Töökindlus ja audit |
| EU AI Act | Euroopa Liit | Tehisintellektisüsteemide riskipõhine regulatsioon (vt allpool tehisintellekti valitsemine). | 6.1, 6.5 Tehisintellekti strateegia ja vastutustundlik tehisintellekt |

## Ligipääsetavus

| Standard | Väljaandja | Skoop (üks rida) | Põhipeatükid / valdkonnad |
| --- | --- | --- | --- |
| WCAG (2.1 / 2.2) | World Wide Web Consortium (W3C) | Juhised ligipääsetava veebisisu jaoks, vastavustasemetega A/AA/AAA. | 5.3 Ligipääsetavus; 5.1–5.6 UX ja esiliides |
| WAI-ARIA | World Wide Web Consortium (W3C) | Rollid, olekud ja omadused ligipääsetavate rikkalike Interneti-rakenduste jaoks. | 5.3, 5.6 Ligipääsetavus ja esiliides |
| Section 508 | USA Access Board / USA föderaalseadus | Ligipääsetavusnõuded USA föderaalsele IKT-le, joondatud WCAG-ga. | 5.3 Ligipääsetavus (USA valitsus) |
| EN 301 549 | ETSI / CEN / CENELEC | Euroopa ligipääsetavusnõuded IKT hankele, joondatud WCAG-ga. | 5.3 Ligipääsetavus (ELi avalik sektor) |
| ADA (Americans with Disabilities Act) | USA Kongress | Kodanikuõiguste seadus, mis keelab puude alusel diskrimineerimise, rakendatud digitaalteenustele. | 5.3 Ligipääsetavus |
| ISO/IEC 40500 | ISO / IEC | WCAG 2.0 rahvusvaheline vastuvõtmine ametliku standardina. | 5.3 Ligipääsetavus |

## Tehisintellekti valitsemine

| Raamistik / regulatsioon | Väljaandja | Skoop (üks rida) | Põhipeatükid / valdkonnad |
| --- | --- | --- | --- |
| NIST AI Risk Management Framework (AI RMF) | National Institute of Standards and Technology | Vabatahtlik raamistik tehisintellekti riski valitsemiseks, kaardistamiseks, mõõtmiseks ja haldamiseks. | 6.1, 6.5 Tehisintellekti strateegia ja vastutustundlik tehisintellekt |
| ISO/IEC 42001 | ISO / IEC | Nõuded tehisintellekti juhtimissüsteemile (AIMS). | 6.1, 6.5 Tehisintellekti valitsemine |
| ISO/IEC 23894 | ISO / IEC | Juhised tehisintellektispetsiifiliseks riskihalduseks. | 6.5 Vastutustundlik ja usaldusväärne tehisintellekt |
| EU AI Act | Euroopa Liit | Riskitasanditega õiguslikud kohustused tehisintellektisüsteemide pakkujatele ja kasutuselevõtjatele. | 6.1, 6.3, 6.5 Tehisintellekti rakendused ja valitsemine |
| OECD AI Principles | Organisation for Economic Co-operation and Development | Väärtuspõhised põhimõtted usaldusväärseks tehisintellektiks, poliitikale mõjukad. | 6.5, 10.5 Vastutustundlik tehisintellekt ja eetika |

## Kvaliteet ja protsess

| Standard / raamistik | Väljaandja | Skoop (üks rida) | Põhipeatükid / valdkonnad |
| --- | --- | --- | --- |
| ISO/IEC 25010 | ISO / IEC | Tarkvaratoote kvaliteedimudel (funktsionaalne sobivus, töökindlus, turvalisus jne). | 2.2, 2.4 Disain ja testimine |
| ISO/IEC/IEEE 12207 | ISO / IEC / IEEE | Tarkvara elutsükli protsessid. | 1.4, 10.1 Töötamisviisid ja programmijuhtimine |
| ISO 9001 | ISO | Nõuded üldisele kvaliteedijuhtimissüsteemile. | 10.2 Risk, audit ja kindlus |
| CMMI | ISACA / CMMI Institute | Küpsusmudel protsessivõimekuse ja parendamise jaoks. | 10.1, 10.2 Programmijuhtimine ja kindlus |
| DORA mõõdikud | DevOps Research and Assessment (Google Cloud) | Neli peamist tarnejõudluse mõõdikut tarkvarameeskondadele. | 8.1, 8.4, 9.1 Tarne, platvorm, töökindlus |
| SPACE raamistik | Microsofti / GitHubi teadlased | Mitmemõõtmeline mudel arendajate tootlikkuse mõõtmiseks. | 1.3, 8.4 Kasv ja arendajakogemus |
| ITIL | AXELOS / PeopleCert | IT-teenuste halduse praktikate raamistik. | 9.1, 9.3 Töökindlus ja intsidendihaldus |

## Arhitektuur

| Standard / raamistik | Väljaandja | Skoop (üks rida) | Põhipeatükid / valdkonnad |
| --- | --- | --- | --- |
| ISO/IEC/IEEE 42010 | ISO / IEC / IEEE | Standard arhitektuurikirjelduse ja vaatepunktide jaoks. | 2.7, 3.1 Dokumentatsioon ja arhitektuuri alused |
| TOGAF | The Open Group | Ettevõtte arhitektuuri raamistik ja arendusmeetod. | 3.1, 10.1 Arhitektuur ja portfellijuhtimine |
| C4 model | Kogukond (Simon Brown) | Neljatasandiline lähenemine tarkvaraarhitektuuri visualiseerimiseks. | 2.7, 3.1 Dokumentatsioon ja arhitektuur |
| arc42 | Kogukond (Starke / Hruschka) | Mall arhitektuuridokumentatsiooni struktureerimiseks. | 2.7, 3.1 Dokumentatsioon ja arhitektuur |
| ADR-id | Kogukonna praktika | Kerged kirjed oluliste arhitektuuriotsuste kohta. | 1.5, 2.7, 3.1 Otsustamine ja dokumentatsioon |

## Pilv ja DevOps

| Standard / raamistik | Väljaandja | Skoop (üks rida) | Põhipeatükid / valdkonnad |
| --- | --- | --- | --- |
| CIS Benchmarks | Centre for Internet Security | Konsensuspõhised turvalise konfiguratsiooni lähtetasemed süsteemidele ja pilvele. | 4.3, 8.2 Infrastruktuuri turvalisus ja IaC |
| CNCF landscape and projects | Cloud Native Computing Foundation | Ökosüsteem ja standardid pilvekeskseks arvutuseks (nt Kubernetes). | 8.3 Konteinerid ja pilvekeskne |
| OCI (Open Container Initiative) | Open Container Initiative (Linux Foundation) | Avatud standardid konteineripildi ja käitusaja vormingutele. | 8.3 Konteinerid ja pilvekeskne |
| OpenTelemetry | Cloud Native Computing Foundation | Müüjaneutraalne standard telemeetriale (jäljed, mõõdikud, logid). | 9.2 Jälgitavus ja monitooring |
| Open Policy Agent (OPA) | Cloud Native Computing Foundation | Üldotstarbeline poliitikamootor poliitikaks koodina. | 4.6, 8.2, 8.3 Vastavus, IaC, orkestreerimine |
| SRE praktikad | Google (laialdaselt kasutusele võetud) | SLI/SLO/veaeelarve-põhine lähenemine töökindlate teenuste käitamiseks. | 9.1 Saidi usaldusväärsuse inseneeria |
| FinOps Framework | FinOps Foundation | Praktikad pilve finantshalduseks ja kulude vastutuseks. | 9.4 Kulu, jätkusuutlikkus, roheline tarkvara |

## Andmed

| Standard / raamistik | Väljaandja | Skoop (üks rida) | Põhipeatükid / valdkonnad |
| --- | --- | --- | --- |
| DAMA-DMBOK | DAMA International | Teadmistekogum, mis korraldab andmehalduse distsipliinid. | 7.1 Andmestrateegia ja valitsemine |
| ISO/IEC 38505 | ISO / IEC | Andmete kui organisatsioonilise vara valitsemine. | 7.1 Andmete valitsemine |
| ISO 8000 | ISO | Andmekvaliteedi ja peaandmete standardid. | 7.1, 7.2 Andmete valitsemine ja inseneeria |
| Data mesh | Kogukond (Zhamak Dehghani) | Detsentraliseeritud, domeenile orienteeritud lähenemine andmetele kui tootele. | 7.1, 7.2 Andmestrateegia ja inseneeria |
| DCAM | EDM Council | Andmehalduse võimekuse hindamismudel. | 7.1 Andmestrateegia ja valitsemine |

## Märkused skoobi ja muutuste kohta

Standardid ja regulatsioonid arenevad. Versiooninumbrid (näiteks WCAG 2.1 versus 2.2 või ISO redaktsiooniaastad) ja kontrollikataloogid muutuvad aja jooksul ning uusi seadusi (näiteks sektorispetsiifilised tehisintellekti ja vastupidavuse regulatsioonid) tekib jätkuvalt. Käsitlege seda lisa lähtekaardina: kinnitage kehtiv versioon, jurisdiktsioon ja kohaldatavus, enne kui tugined mis tahes kirjele vastavuse või hanke otsuses. Kus juhendi peatükid ja see lisa erinevad üksikasjades, valitseb alati autoriteetne allikadokument.


---

# Soovitatav lugemine

See lisa on kureeritud, kommenteeritud lugemisnimekiri, mis hõlmab juhendi kõiki valdkondi. See eelistab töid, mis on kujundanud praktikat suures mahus: tunnustatud klassikud, rangeid viiteid ning standardid ja aruanded, mille vastu suured, ettevõtte ja valitsuse meeskonnad end mõõdavad.

Iga kirje annab pealkirja ja autori(d), millele järgneb üks lause selle kohta, miks see loeb. Nimekiri on korraldatud raamatu kümne osa alla. Lugege valikuliselt: valige kaks või kolm tööd, mis on teie praegusele valule kõige lähemal, mitte kogu riiulit. Kus töö hõlmab mitut valdkonda, on see paigutatud sinna, kus see on kõige kasulikum; paljud kuuluksid mitmesse ossa.

Märkus standardite kohta: organid nagu NIST, OWASP, W3C/WCAG, ISO ja DORA programm avaldavad elavaid dokumente, mida perioodiliselt üle vaadatakse. Viidake kehtivale versioonile ja lugege seda; allolevad märkused kirjeldavad nende püsivat eesmärki.

## Alused: kultuur, inimesed ja protsess

- **Accelerate: The Science of Lean Software and DevOps**. Nicole Forsgren, Jez Humble, Gene Kim. Uuringualus, mis näitab, et tarnejõudlus ennustab organisatsiooni jõudlust, ja määratleb selle mõõtmiseks mõõdikud (nüüd nimetatud DORA).
- **The Phoenix Project**. Gene Kim, Kevin Behr, George Spafford. Äriromaan, mis teeb voo, pooleli oleva töö ja DevOps-i „kolm teed“ intuitiivseks nii juhtidele kui skeptikutele.
- **Team Topologies: Organising Business and Technology Teams for Fast Flow**. Matthew Skelton ja Manuel Pais. Praktiline sõnavara (vooga joondatud, platvormi, võimaldavad ja keeruka alamsüsteemi meeskonnad) hea tarkvara tootvate organisatsioonide kavandamiseks.
- **An Elegant Puzzle: Systems of Engineering Management**. Will Larson. Põllul testitud raamistikud meeskondade suuruse valikuks, organisatsioonilise kasvu haldamiseks ja inseneerijuhtimise korduvate otsuste tegemiseks.
- **Staff Engineer: Leadership Beyond the Management Track**. Will Larson. Määratleb staff-plus arhetüübid ja tehnilise juhtimise tee neile, kes soovivad mõju ilma juhiks saamata.
- **The Manager's Path**. Camille Fournier. Etapp-etapi haaval juhend tehnilisest juhist tegevjuhini, mis ankurdab karjääriredelid ja ülemineku juhtimisse.
- **The Staff Engineer's Path**. Tanya Reilly. Staff-plus kirjanduse kaaslane, mis keskendub tehnilise juhtimise, mõjutamise ja volituseta suunamise igapäevatööle.
- **Peopleware: Productive Projects and Teams**. Tom DeMarco ja Timothy Lister. Püsiv argument, et tarkvara keskprobleemid on sotsioloogilised, mitte tehnilised.
- **The Mythical Man-Month**. Frederick P. Brooks Jr. Brooksi seaduse ja olemusliku-versus-juhusliku keerukuse eristuse päritolu, mis ikka valitseb komplekteerimist ja ajastamist.
- **The Fearless Organisation: Creating Psychological Safety in the Workplace**. Amy C. Edmondson. Uuringualus süüdistuseta kultuurile ja turvalisusele, mis teeb rikketest õppimise võimalikuks.
- **Thinking, Fast and Slow**. Daniel Kahneman. Kognitiivse kallutatuse otsustav ülevaade, oluline struktureeritud intervjuude, kalibreerimise ja ausa otsustamise jaoks.

## Programmeerimisoskus ja koodikvaliteet

- **The Pragmatic Programmer: Your Journey to Mastery**. Andrew Hunt ja David Thomas. Professionaalsete harjumuste (DRY, ortogonaalsus, jälitusmürsud) alusloend, mis määratleb, mida meisterlikkus tähendab.
- **Refactoring: Improving the Design of Existing Code**. Martin Fowler. Käitumist säilitavate teisenduste kanooniline kataloog ning pideva, testidega toetatud koodiparenduse distsipliin.
- **Clean Code: A Handbook of Agile Software Craftsmanship**. Robert C. Martin. Laialdaselt kasutatav (ja vaidlustatud) standard nimetamise, funktsioonide ja loetavuse jaoks, mis kujundab paljude meeskondade ülevaatusootusi.
- **Code Complete**. Steve McConnell. Põhjalik, tõenditele viitav ehituspraktikate käsiraamat, mis jääb põhjalikuks lähtetasemeks programmeerimise kvaliteedile.
- **Test-Driven Development: By Example**. Kent Beck. Algne, praktiline sissejuhatus punane-roheline-refaktoreeri tsüklisse ja testid-ees disaini.
- **Working Effectively with Legacy Code**. Michael Feathers. Otsustav tööriistakomplekt testide lisamiseks koodile, millel neid pole, ja selle turvaliseks muutmiseks; asendamatu pikaealiste süsteemide jaoks.
- **Growing Object-Oriented Software, Guided by Tests**. Steve Freeman ja Nat Pryce. Läbitöötatud demonstratsioon väljastpoolt-sissepoole TDD-st, mockimisest ja disaini arendamisest testide kaudu.
- **A Philosophy of Software Design**. John Ousterhout. Terav, arvamusega käsitlus keerukusest, sügavatest moodulitest ja teabe peitmisest, mis viljakalt vaidlustab osa „puhta koodi“ ortodoksiast.

## Arhitektuur ja süsteemid

- **Designing Data-Intensive Applications**. Martin Kleppmann. Üks parim kaasaegne viide salvestuse, replikatsiooni, partitsioneerimise, järjepidevuse ja vooluprotsessimise kompromissidele suures mahus.
- **Fundamentals of Software Architecture: An Engineering Approach**. Mark Richards ja Neal Ford. Lai, värske ülevaade arhitektuuristiilidest, omadustest ning arhitekti rollist ja otsustamisest.
- **Software Architecture: The Hard Parts**. Neal Ford, Mark Richards, Pramod Sadalage, Zhamak Dehghani. Otsustele keskendunud käsitlus hajusarhitektuuri kompromissidest, teenuse granulaarsusest ja andmeomandist.
- **Building Evolutionary Architectures**. Neal Ford, Rebecca Parsons, Patrick Kua. Tutvustab sobivusfunktsioone ja arhitektuuri, mis on kavandatud aja jooksul turvaliselt muutuma.
- **Domain-Driven Design: Tackling Complexity in the Heart of Software**. Eric Evans. Piiritletud kontekstide, kõikjaloleva keele ja agregaatide päritolu: kaasaegse teenusedisaini sõnavara.
- **Building Microservices: Designing Fine-Grained Systems**. Sam Newman. Viide dekompositsioonile, teenusepiiridele, juurutusele ja mikroteenuste organisatsioonilistele tagajärgedele.
- **Monolith to Microservices**. Sam Newman. Mustrite kataloog järkjärguliseks dekompositsiooniks, nagu kägistajaviigi ja abstraktsioonipõhine haru, ilma riskantse suure paugu ümberkirjutuseta.
- **Patterns of Enterprise Application Architecture**. Martin Fowler. Nimetatud mustrite viide (repository, unit of work ja muud), mis andis ettevõtte süsteemidele jagatud keele.
- **Enterprise Integration Patterns**. Gregor Hohpe ja Bobby Woolf. Otsustav sõnumimustrite kataloog, mis toetab sündmuspõhist ja asünkroonset arhitektuuri.
- **Release It! Design and Deploy Production-Ready Software**. Michael T. Nygard. Kaitselüliti, vaheseina ja muude stabiilsusmustrite allikas süsteemidele, mis päris tootmise üle elavad.
- **Design Patterns: Elements of Reusable Object-Oriented Software**. Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides („Gang of Four“). Ajalooliselt otsustav objektorienteeritud mustrite kataloog ja jagatud disainisõnavara.

## Turvalisus, privaatsus ja usaldus

- **Threat Modelling: Designing for Security**. Adam Shostack. Praktiline, põhjalik juhend STRIDE-ile ja struktureeritud ohumodelleerimisele rutiinse inseneeriapraktikana.
- **Security Engineering: A Guide to Building Dependable Distributed Systems**. Ross Anderson. Entsüklopeediline viide sellele, kuidas päris süsteemid ebaõnnestuvad ja kuidas ehitada rünnakule vastupidavaid.
- **The Tangled Web: A Guide to Securing Modern Web Applications**. Michal Zalewski. Range ekskursioon brauseri turvamudelisse ja peentesse viisidesse, kuidas veebiplatvormid naiivseid eeldusi reedavad.
- **Cryptography Engineering**. Niels Ferguson, Bruce Schneier, Tadayoshi Kohno. Praktiku juhend krüptograafia õigeks kasutamiseks ja levinud, ohtlike vigade vältimiseks.
- **Building Secure and Reliable Systems**. Heather Adkins jt (Google). Google'i süntees turvalisusest ja töökindlusest kui läbipõimunud omadustest, mis kavandatakse algusest peale.
- **Zero Trust Networks**. Evan Gilman ja Doug Barth. Selge käsitlus ära-kunagi-usalda-alati-kontrolli võrguarhitektuuri põhimõtetest ja mehaanikast.
- **OWASP Top 10**. OWASP Foundation. Kõige kriitilisemate veebirakenduste turvariskide konsensuslik lähtetase, millele viitavad poliitika ja audit kogu maailmas.
- **OWASP Application Security Verification Standard (ASVS)**. OWASP Foundation. Astmeline, testitav turvanõuete kontrollnimekiri, mis sobib lepingutele ja vastuvõtukriteeriumidele.
- **NIST SP 800-53: Security and Privacy Controls for Information Systems and Organisations**. NIST. Kontrollikataloog USA föderaalse turvalisuse südames ja FedRAMP ning FISMA volituse alus.
- **NIST Cybersecurity Framework (CSF)**. NIST. Laialdaselt kasutusele võetud tuvasta-kaitse-avasta-reageeri-taasta struktuur turvaprogrammi korraldamiseks.
- **NIST SP 800-207: Zero Trust Architecture**. NIST. Viitemääratlus ja viitearhitektuurid, mis ankurdavad enamikku ettevõtte ja valitsuse nullusalduse programme.

## UX, UI ja tootedisain

- **The Design of Everyday Things**. Don Norman. Alusteos võimalustest, signifikaatoritest, tagasisidest ja inimkesksest disainist, mis kehtib kaugelt füüsiliste objektide väliselt.
- **Don't Make Me Think, Revisited**. Steve Krug. Tihe, püsiv argument ilmselge kasutatavuse ja odava, sagedase kasutatavuse testimise väärtuse kohta.
- **About Face: The Essentials of Interaction Design**. Alan Cooper, Robert Reimann, David Cronin. Põhjalik viide interaktsioonidisainile, persoonidele ja eesmärgisuunatud disainile.
- **Design Systems: A Practical Guide**. Alla Kholmatova. Maandatud ülevaade järjepidevate, taaskasutatavate komponendisüsteemide ehitamisest ja nende taga olevast jagatud keelest.
- **Refactoring UI**. Adam Wathan ja Steve Schoger. Praktiline, näidetepõhine juhend visuaalseks lihvimiseks inseneridele, kes kavandavad liideseid ilma ametliku koolituseta.
- **Letting Go of the Words: Writing Web Content that Works**. Ginny Redish. Otsustav juhend lihtsa keele ja ülesandekeskse sisudisaini kohta.
- **Inclusive Design Patterns / Accessibility for Everyone**. Heydon Pickering; Laura Kalbag. Praktilised kaaslased liideste ehitamiseks, mis töötavad kogu inimvõimete spektrile.
- **A Web for Everyone: Designing Accessible User Experiences**. Sarah Horton ja Whitney Quesenbery. Põhimõttepõhine sild ligipääsetavusstandardite ja hea kasutajakogemuse vahel.
- **Web Content Accessibility Guidelines (WCAG) 2.2**. W3C. Rahvusvaheliselt viidatud standard (tajutav, käsitsetav, arusaadav, töökindel), mis on enamiku ligipääsetavusseaduse taga.
- **U.S. Web Design System (USWDS)**. USA valitsus. Töötav näide ligipääsetavast, standarditel põhinevast disainisüsteemist, mis on ehitatud avalikele teenustele suures mahus.

## Tehisintellekt ja masinõpe

- **Designing Machine Learning Systems**. Chip Huyen. Juhtiv praktiline juhend tootmise ML-süsteemide otsast otsani ehitamiseks: andmed, tunnused, juurutus ja jälgimine.
- **Reliable Machine Learning: Applying SRE Principles to ML in Production**. Cathy Chen jt. Laiendab SRE distsipliini (SLO-d, jälgimine, intsidendile reageerimine) masinõppesüsteemidele.
- **Deep Learning**. Ian Goodfellow, Yoshua Bengio, Aaron Courville. Standardne akadeemiline viide kaasaegsete neurovõrkude aluseks olevale teooriale ja meetoditele.
- **AI Engineering: Building Applications with Foundation Models**. Chip Huyen. Värske juhend suurtel alusmudelitel ehitatud rakenduste kavandamiseks, hindamiseks ja käitamiseks.
- **Weapons of Maths Destruction**. Cathy O'Neil. Elav argument algoritmilise vastutuse ja uurimata mudelite päris kahju kohta, oluline avaliku sektori tehisintellekti jaoks.
- **Interpretable Machine Learning**. Christoph Molnar. Põhjalik, vabalt kättesaadav viide mudelite ja nende ennustuste selgitatavuse meetoditele.
- **NIST AI Risk Management Framework (AI RMF 1.0)**. NIST. Viiteraamistik tehisintellekti riski valitsemiseks, kaardistamiseks, mõõtmiseks ja haldamiseks, millele viidatakse üha enam poliitikas ja hanketes.

## Andmed, analüütika ja sisenägemus

- **The Data Warehouse Toolkit: The Definitive Guide to Dimensional Modelling**. Ralph Kimball ja Margy Ross. Kanooniline viide tärnskeemidele ja dimensionaalsele modelleerimisele analüütika jaoks.
- **Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing**. Ron Kohavi, Diane Tang, Ya Xu. Autoriteetne juhend eksperimentide käitamiseks, mis annavad usaldusväärseid, tegutsemiskõlblikke tulemusi suures mahus.
- **Fundamentals of Data Engineering**. Joe Reis ja Matt Housley. Müüjaneutraalne kaart kaasaegsest andmete elutsüklist ja selle taga olevatest inseneeriapraktikatest.
- **Data Mesh: Delivering Data-Driven Value at Scale**. Zhamak Dehghani. Domeenile orienteeritud, tootekeskse andmete korraldamise lähenemise alusteos suures mahus.
- **Storytelling with Data**. Cole Nussbaumer Knaflic. Praktiline juhend ausaks, selgeks andmete visualiseerimiseks ja sisenägemuse edastamiseks otsustajatele.
- **The Visual Display of Quantitative Information**. Edward R. Tufte. Alusteos graafilisest terviklikkusest, andme-tindist ja andmete ausa näitamise eetikast.
- **DAMA-DMBOK: Data Management Body of Knowledge**. DAMA International. Põhjalik viiteraamistik andmete valitsemisele, haldamisele, kvaliteedile ja kataloogimisele.
- **The Book of Why**. Judea Pearl ja Dana Mackenzie. Loetav sissejuhatus põhjuslikkuse järeldamisse, elutähtis korrelatsioonilt kaitstavatele otsustele liikumiseks.

## Automatiseerimine, DevOps ja platvormiinseneeria

- **The DevOps Handbook**. Gene Kim, Jez Humble, Patrick Debois, John Willis. Põhjalik käsiraamat, mis tõlgib „kolm teed“ konkreetseteks praktikateks voo, tagasiside ja pideva õppimise jaoks.
- **Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation**. Jez Humble ja David Farley. Alusteos juurutustorustike, automatiseerimise ning tarkvara turvalise ja sagedase väljalaskmise kohta.
- **Infrastructure as Code: Managing Servers in the Cloud**. Kief Morris. Viide infrastruktuuri käsitlemisele tarkvarana: moodulid, testimine, muutumatus ja triiv.
- **Team Topologies**. Matthew Skelton ja Manuel Pais. (Vt Alused.) Oluline ka siin platvormimeeskondade ja nende pakutava arendajakogemuse kujundamiseks.
- **Kubernetes Patterns**. Bilgin Ibryam ja Roland Huß. Taaskasutatavate mustrite kataloog pilvekesksete rakenduste kavandamiseks Kubernetesel.
- **Software Engineering at Google**. Titus Winters, Tom Manshreck, Hyrum Wright. Kuidas inseneeriapraktikad nagu testimine, ülevaatus, tööriistad ja sõltuvuste haldus skaleeruvad kümnetele tuhandetele inseneridele aastakümnete jooksul.
- **The Twelve-Factor App**. Adam Wiggins (Heroku). Tihe, mõjukas manifest kaasaskantavate, skaleeritavate, pilvekeskete teenuste ehitamiseks.
- **DORA State of DevOps Report**. DORA / Google Cloud (iga-aastane). Käimasolev uurimisprogramm nelja peamise tarnemõõdiku ja jõudlust juhtivate võimekuste taga.

## Operatsioonid, töökindlus ja jälgitavus

- **Site Reliability Engineering: How Google Runs Production Systems**. Betsy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy (toim.). Alusteos, mis määratleb SLI-d, SLO-d, veaeelarved ja töökindluse inseneeria distsipliini.
- **The Site Reliability Workbook**. Betsy Beyer jt (toim.). Praktiline kaaslane praktiliste näidete, läbitöötatud SLO-de ja teostusjuhistega.
- **Observability Engineering**. Charity Majors, Liz Fong-Jones, George Miranda. Jälgitavuse kaasaegne määratlus, kõrge kardinaalsusega andmed ja tundmatute tundmatute silumine tootmises.
- **Implementing Service Level Objectives**. Alex Hidalgo. Põhjalik, praktiline juhend SLO-de ja veaeelarvete hästi kavandamiseks, mõõtmiseks ja kasutamiseks.
- **Release It!**. Michael T. Nygard. (Vt Arhitektuur.) Alusteos ka siin tootmise stabiilsusmustrite ja vastupidavate süsteemide käitamise kohta.
- **The Art of Capacity Planning**. Arun Kejariwal ja John Allspaw. Andmepõhine lähenemine nõudluse prognoosimisele ja võimekuse planeerimisele kasvavatele süsteemidele.
- **Chaos Engineering: System Resiliency in Practice**. Casey Rosenthal ja Nora Jones. Otsustav käsitlus rikete tahtlikust süstimisest süsteemi vastupidavuse usalduse ehitamiseks.
- **Google SRE Book, Chapter on Postmortems**. Google. Laialdaselt jäljendatud mudel süüdistuseta järelanalüüsideks ja intsidentidest õppimiseks.

## Ettevõte, valitsus ja avalik huvi

- **Working in Public: The Making and Maintenance of Open Source Software**. Nadia Eghbal. Oluline uuring sellest, kuidas avatud lähtekoodi tegelikult säilitatakse, ja hooldaja koormus sõltuvuste taga, millele ettevõtted toetuvad.
- **Recoding America: Why Government Is Failing in the Digital Age and How We Can Do Better**. Jennifer Pahlka. Selgesilmne ülevaade sellest, miks avaliku sektori tehnoloogia ebaõnnestub ja kuidas tarnekeskne reform seda parandada saab.
- **Digital Transformation at Scale: Why the Strategy Is Delivery**. Andrew Greenway jt. Õppetunnid Ühendkuningriigi valitsuse digiteenistuselt avalike teenuste muutmise kohta tarnides, mitte planeerides.
- **Project to Product**. Mik Kersten. Flow Framework suurte ettevõtete nihutamiseks projektipõhiselt rahastuselt vastupidavatele tootevääruvoogudele.
- **Escaping the Build Trap**. Melissa Perri. Kuidas organisatsioonid ajavad väljundi segi tulemusega ja kuidas tootejuhtimine seda parandab, otsese asjakohasusega portfelli- ja programmivalitsemisele.
- **U.S. Digital Services Playbook**. U.S. Digital Service. Tihe komplekt käike tõhusate, kasutajakesksete valitsuse digiteenuste tarnimiseks.
- **GOV.UK Service Manual and Service Standard**. UK Government Digital Service. Töötav, avaldatud standard heade avalike teenuste ehitamiseks, mida teised valitsused laialdaselt jäljendavad.
- **NIST SP 800-37: Risk Management Framework**. NIST. Protsessiraamistik tegutsemisloa (ATO) ja pideva jälgimise taga USA föderaalsüsteemides.
- **The FinOps Foundation Framework**. FinOps Foundation. Viitemudel pilvekulude nähtavuse, optimeerimise ja vastutuse jaoks rahanduse ja inseneeria vahel.

## Kuidas seda nimekirja kasutada

- **Alustage oma valust.** Kui juurutused on aeglased ja hirmutavad, lugege enne muud *Accelerate*, *Continuous Delivery* ja *DORA* aruandeid.
- **Lugege aastakümne, mitte sprindi jaoks.** Eelistage töid, mis selgitavad püsivaid põhimõtteid, nendele, mis on seotud konkreetse tööriistaversiooniga.
- **Kontrollige standardite kehtivat väljaannet.** NIST, OWASP, WCAG, ISO ja DORA vaatavad oma väljaandeid üle; töötage alati viimase väljalaske põhjal ja märkige versioon oma poliitikatesse.
- **Ehitage jagatud riiul.** Meeskond, kes on lugenud kaks või kolm neist raamatutest koos, vaidleb vähem ja otsustab kiiremini, sest nad jagavad sõnavara ja viitepunktide kogumit.
- **Vt ka peatükki 12.5** viidatud standardite ja raamistike täieliku indeksi kohta ning **peatükki 12.6** selle kohta, kuidas järjestada nende tööde kirjeldatud praktikate kasutuselevõttu.
