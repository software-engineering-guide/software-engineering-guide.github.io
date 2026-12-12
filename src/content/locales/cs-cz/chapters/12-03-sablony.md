# 12.3 Šablony

Tyto šablony jsou výchozí body připravené ke zkopírování. Kteroukoli přeneste do wiki, repozitáře nebo tiketového systému a vyplňte zástupné údaje v závorkách. Poznámky kurzívou a vložené komentáře vysvětlují, co do kterého oddílu patří; po vyplnění oddílu je smažte. Šablony držte lehké: šablona, kterou je rychlejší přeskočit než vyplnit, se používat nebude. Nadpisy a oddíly přizpůsobte své organizaci, ale zachovejte záměr každé části.

Několik konvencí použitých níže:

- Text v `[hranatých závorkách]` je zástupný údaj k nahrazení.
- Text psaný _kurzívou_ nebo v `<!-- komentářích -->` je návod ke smazání.
- Hotový dokument držte tak krátký, jak může být, a přitom stále odpovídá na své otázky.

## Záznam architektonického rozhodnutí (ADR)

```markdown
# ADR [NNNN]: [Krátký název rozhodnutí]

- Stav: [Navrženo | Přijato | Zastaralé | Nahrazeno ADR-XXXX]
- Datum: [RRRR-MM-DD]
- Rozhodující: [jména nebo role]
- Konzultovaní: [jména nebo role]

## Kontext

<!-- Jaký problém, síla nebo omezení toto rozhodnutí vyvolává?
     Fakta a požadavky uveďte neutrálně. Zahrňte jen to, co budoucí
     čtenář potřebuje, aby pochopil, proč bylo rozhodnutí nutné. -->

## Rozhodnutí

<!-- Volbu uveďte jednou nebo dvěma jasnými větami: „Budeme ...“ -->

## Zvažované alternativy

<!-- Uveďte realistické možnosti, které jste vážili, a proč která byla
     nebo nebyla vybrána. Měly by tu být alespoň dvě alternativy. -->

- Možnost A: [shrnutí]; zamítnuta, protože [důvod].
- Možnost B: [shrnutí]; zamítnuta, protože [důvod].
- Zvolená možnost: [shrnutí]; zvolena, protože [důvod].

## Důsledky

<!-- Poctivé výsledky rozhodnutí, dobré i špatné. -->

- Kladné: [získané přínosy]
- Záporné: [přijaté náklady, rizika nebo omezení]
- Navazující: [migrace, nová práce nebo rozhodnutí, které to spouští]

## Související

<!-- Odkazy na dřívější ADR, RFC, tikety nebo dokumenty, kterých se to týká. -->
```

## RFC / návrhový dokument

```markdown
# RFC: [Název]

- Autor(ři): [jména]
- Stav: [Koncept | V recenzi | Schváleno | Zamítnuto | Implementováno]
- Recenzenti: [jména nebo role]
- Vytvořeno: [RRRR-MM-DD]
- Naposledy upraveno: [RRRR-MM-DD]
- Tiket / sledování: [odkaz]

## Shrnutí

<!-- Jeden odstavec: co to navrhuje a proč na tom záleží. Čtenář by
     měl pochopit podstatu jen z tohoto oddílu. -->

## Problém a motivace

<!-- Jaký problém řešíme? Koho se dotýká? Co se stane, když neuděláme
     nic? Uveďte relevantní pozadí a omezení. -->

## Cíle a necíle

- Cíle: [jak vypadá úspěch, pokud možno měřitelně]
- Necíle: [výslovně mimo rozsah, aby se rozsah nerozrůstal]

## Navrhované řešení

<!-- Jádro dokumentu. Popište přístup, architekturu, datový model,
     rozhraní a klíčové toky. Kde pomohou, použijte diagramy.
     Vysvětlete, jak to funguje, ne jen co to je. -->

## Zvažované alternativy

<!-- Jiné přístupy a proč nebyly zvoleny. Čtenáři to ukazuje, že byl
     návrhový prostor prozkoumán. -->

## Dopady a rizika

- Bezpečnost a soukromí: [dopady a zmírnění]
- Výkon a škálování: [očekávaná zátěž a chování]
- Provozovatelnost: [sledování, způsoby selhání, zavádění, návrat]
- Náklady: [dopad na infrastrukturu nebo licence]
- Zpětná kompatibilita: [migrace a ukončení podpory]

## Plán testování a zavádění

<!-- Jak se bude změna bezpečně ověřovat a vydávat. -->

## Otevřené otázky

<!-- Nevyřešené otázky, k nimž chcete názor recenzentů. -->
```

## Postmortem / rozbor incidentu (bezvinný)

```markdown
# Postmortem: [Název incidentu]

- ID incidentu: [ID]
- Datum incidentu: [RRRR-MM-DD]
- Autoři: [jména]
- Stav: [Koncept | Konečný]
- Závažnost: [SEV1 | SEV2 | SEV3]

> Tento rozbor je bezvinný. Zaměřujeme se na systémy a přispívající
> faktory, ne na jednotlivce. Cílem je učit se a zabránit opakování.

## Shrnutí

<!-- Dvě nebo tři věty: co se stalo, jaký byl dopad a jak se to
     vyřešilo, srozumitelně i pro neodborníka. -->

## Dopad

- Trvání: [od začátku po obnovu, s časovým pásmem]
- Dotčení uživatelé: [rozsah a počet]
- Obchodní dopad: [tržby, SLA, pověst nebo jiné]

## Časová osa

<!-- Věcný sled událostí s časovými razítky. Zahrňte detekci,
     eskalaci, klíčové akce a obnovu. -->

- [HH:MM] [událost]
- [HH:MM] [událost]

## Přispívající faktory

<!-- Řetěz podmínek, které k incidentu vedly. Upřednostňujte
     „přispívající faktory“ před jedinou kořenovou příčinou. -->

## Detekce a reakce

- Jak byl zjištěn? [upozornění, hlášení zákazníka apod.]
- Co reakci pomohlo?
- Co reakci zpomalilo?

## Co šlo dobře

<!-- Oceňte účinné akce a ochranné prvky, které zabraly. -->

## Akční body

<!-- Konkrétní, s vlastníkem a termínem. Řešte prevenci, detekci a
     zmírnění. Sledujte je v běžném backlogu. -->

| Akce | Vlastník | Termín | Typ (prevence/detekce/zmírnění) | Tiket |
|--------|-------|----------|--------------------------------|--------|
| [akce] | [jméno] | [datum] | [typ] | [odkaz] |

## Poučení

<!-- Co si z toho má odnést širší organizace. -->
```

## Model hrozeb (podle STRIDE)

```markdown
# Model hrozeb: [Název systému nebo funkce]

- Autor(ři): [jména]
- Datum: [RRRR-MM-DD]
- Recenzenti: [bezpečnostní kontakt, vlastníci]
- Rozsah: [co je a co není pokryto]

## Přehled systému

<!-- Stručný popis systému, jeho účelu a uživatelů. -->

## Aktiva

<!-- Co stojí za ochranu: data, přihlašovací údaje, funkce, pověst.
     U každého uveďte citlivost. -->

## Hranice důvěry a datové toky

<!-- Popište nebo zakreslete komponenty, datová úložiště, vnější
     entity a hranice, kde se mění důvěra. -->

## Hrozby (STRIDE)

<!-- U každého prvku zvažte kategorie STRIDE. Zaznamenejte každou
     věrohodnou hrozbu, její riziko a zmírnění nebo přijaté riziko. -->

| Hrozba | Kategorie STRIDE | Dotčený prvek | Riziko (N/S/V) | Zmírnění | Stav |
|--------|-----------------|------------------|--------------|------------|--------|
| [hrozba] | Spoofing | [prvek] | [riziko] | [kontrola] | [otevřeno/zmírněno/přijato] |
| [hrozba] | Tampering | [prvek] | [riziko] | [kontrola] | [stav] |
| [hrozba] | Repudiation | [prvek] | [riziko] | [kontrola] | [stav] |
| [hrozba] | Information disclosure | [prvek] | [riziko] | [kontrola] | [stav] |
| [hrozba] | Denial of service | [prvek] | [riziko] | [kontrola] | [stav] |
| [hrozba] | Elevation of privilege | [prvek] | [riziko] | [kontrola] | [stav] |

## Předpoklady a závislosti

<!-- Bezpečnostní předpoklady, o které se opíráte, a vnější kontroly,
     kterým důvěřujete. -->

## Otevřené otázky a další kroky

<!-- Hrozby vyžadující další práci, sledované jako tikety. -->
```

## Runbook

```markdown
# Runbook: [Název úlohy nebo scénáře]

- Služba: [název služby]
- Vlastník: [tým]
- Naposledy přezkoumáno: [RRRR-MM-DD]
- Související upozornění: [názvy upozornění]

## Účel

<!-- Kdy tento runbook použít a čeho dosahuje. -->

## Předpoklady

<!-- Přístupy, nástroje a oprávnění potřebné před zahájením. -->

## Detekce / příznaky

<!-- Co obsluha pozoruje: upozornění, podoby chyb, dashboardy. -->

## Diagnostika

<!-- Kontroly krok za krokem k potvrzení problému a zúžení příčiny.
     Uveďte přesné příkazy, dotazy nebo odkazy na dashboardy. -->

1. [krok a očekávaný výsledek]
2. [krok a očekávaný výsledek]

## Řešení

<!-- Konkrétní seřazené kroky k opravě nebo zmírnění. Označte každý
     riskantní nebo nevratný krok a jak ověřit úspěch. -->

1. [krok]
2. [ověření obnovy]

## Návrat

<!-- Jak akce vrátit zpět, pokud řešení situaci zhorší. -->

## Eskalace

<!-- Koho kontaktovat a kdy eskalovat. Záložní pohotovost, vlastnící
     tým a kontakty na dodavatele. -->

## Reference

<!-- Dashboardy, související runbooky, dokumenty architektury. -->
```

## README služby / záznam v katalogu služeb

```markdown
# [Název služby]

- Vlastnický tým: [tým]
- Pohotovost: [odkaz na rozvrh]
- Úroveň / kritičnost: [Úroveň 1 | 2 | 3]
- Repozitář: [odkaz]
- Stav: [Aktivní | Zastaralé]

## Co dělá

<!-- Jeden odstavec o odpovědnosti služby a jejích konzumentech. -->

## Architektura

<!-- Klíčové komponenty, závislosti (proti proudu i po proudu) a
     odkaz na návrhový dokument nebo diagram. -->

## Rozhraní

- API / endpointy: [odkaz na specifikaci]
- Publikované / konzumované události: [témata]
- Datová úložiště: [databáze, mezipaměti, buckety]

## Běh a nasazení

- Prostředí: [vývoj, staging, produkce]
- Jak nasadit: [odkaz na pipeline a postup]
- Konfigurace a feature flagy: [kde a jak]

## Observabilita

- Dashboardy: [odkazy]
- Upozornění: [odkazy]
- Logy: [kde je najít]
- SLO: [odkaz]

## Provoz

- Runbooky: [odkazy]
- Běžné úlohy: [škálování, restart, zpětné doplnění]
- Známé problémy a omezení: [poznámky]

## Začínáme (pro nové přispěvatele)

<!-- Jak sestavit, testovat a spustit lokálně. -->

## Kontakty

- Slack / chatový kanál: [odkaz]
- Eskalace: [cesta]
```

## Politika SLO a rozpočtu chyb

```markdown
# Politika SLO a rozpočtu chyb: [Název služby nebo cesty]

- Vlastník: [tým]
- Účinnost od: [RRRR-MM-DD]
- Rytmus přezkumu: [např. čtvrtletně]

## Ukazatele úrovně služby (SLI)

<!-- Každý SLI definujte přesně: měřenou veličinu, jak se měří a
     odkud (ideálně z pohledu uživatele). -->

| SLI | Definice | Zdroj dat |
|-----|-----------|-------------|
| Dostupnost | [např. úspěšné požadavky / všechny požadavky] | [zdroj] |
| Latence | [např. podíl požadavků pod X ms] | [zdroj] |

## Cíle (SLO)

| SLI | Cílová hodnota | Měřicí okno |
|-----|--------|--------------------|
| Dostupnost | [např. 99,9 %] | [např. klouzavých 28 dnů] |
| Latence | [např. 95 % pod 300 ms] | [klouzavých 28 dnů] |

## Rozpočet chyb

<!-- Povolená nespolehlivost: 100 % minus cílová hodnota za dané
     okno. Rozpočet uveďte konkrétně (např. minuty za měsíc). -->

- Rozpočet: [odvozená tolerance]

## Politika po vyčerpání rozpočtu

<!-- Dohodnuté důsledky. Formulujte je konkrétně a vymahatelně. -->

- [např. Zmrazit vydávání nekritických funkcí, dokud se rozpočet neobnoví.]
- [např. V příštím plánovacím cyklu upřednostnit práci na spolehlivosti.]
- [např. Eskalovat na vedení inženýrství po dvou porušených oknech za sebou.]

## Politika při zdravém rozpočtu

<!-- Jaké riziko navíc si tým může dovolit, např. rychlejší zavádění. -->

## Upozorňování

<!-- Upozornění na rychlost spalování a prahy navázané na toto SLO. -->
```

## Záznam v registru rizik

```markdown
## Riziko: [Krátký název rizika]

- ID rizika: [ID]
- Datum vznesení: [RRRR-MM-DD]
- Vlastník: [jméno nebo role odpovědná za řízení tohoto rizika]
- Kategorie: [bezpečnost | provoz | compliance | finance | dodávání | dodavatel]
- Stav: [Otevřeno | Zmírňuje se | Přijato | Uzavřeno]

### Popis

<!-- Riziko uveďte jako: příčina -> událost -> důsledek. Co se může
     stát a proč na tom záleží. -->

### Posouzení

- Pravděpodobnost: [Nízká | Střední | Vysoká]
- Dopad: [Nízký | Střední | Vysoký]
- Celkové hodnocení: [odvozeno z pravděpodobnosti x dopadu]

### Současné kontroly

<!-- Co dnes už toto riziko snižuje. -->

### Plán zmírnění

<!-- Plánované akce ke snížení pravděpodobnosti nebo dopadu s
     vlastníky a termíny. Přijímáte-li riziko, zapište, kdo a proč. -->

| Akce | Vlastník | Termín | Stav |
|--------|-------|----------|--------|
| [akce] | [jméno] | [datum] | [stav] |

### Přezkum

- Datum příštího přezkumu: [RRRR-MM-DD]
- Rozhodnutí / poznámky: [případné schválení přijetí nebo změna]
```

## Jednostránkový návrh projektu / produktový brief

```markdown
# [Název projektu nebo produktu]: jednostránkový návrh

- Sponzor: [jméno]
- Vedoucí: [jméno]
- Datum: [RRRR-MM-DD]
- Stav: [Nápad | Schváleno | Probíhá | Dodáno]

## Problém

<!-- Jeden odstavec: problém zákazníka nebo podnikání a doklad, že je
     skutečný a stojí za řešení. -->

## Publikum

<!-- Kdo tento problém má a komu jeho řešení prospěje. -->

## Navrhované řešení

<!-- Krátký popis toho, co postavíme nebo změníme. Zůstaňte na úrovni
     záměru, ne detailů implementace. -->

## Proč teď

<!-- Důvod udělat to teď, ne později. -->

## Metriky úspěchu

<!-- Jak poznáme, že to zabralo. Upřednostňujte měřitelné výsledky. -->

- [metrika a cílová hodnota]

## Rozsah

- V rozsahu: [co uděláme]
- Mimo rozsah: [co neuděláme]

## Rizika a otevřené otázky

<!-- Hlavní nejistoty a závislosti. -->

## Hrubý plán a milníky

<!-- Fáze na vysoké úrovni a přibližné načasování. -->

## Náklady a zdroje

<!-- Potřební lidé, čas a rozpočet. -->
```

## Předávací poznámky pohotovosti

```markdown
# Předání pohotovosti: [RRRR-MM-DD]

- Odcházející: [jméno]
- Nastupující: [jméno]
- Služba(y): [názvy]

## Celkový stav

<!-- Jeden řádek: klid, hluk, nebo probíhající problém. -->

## Otevřené incidenty

<!-- Aktivní nebo nedávno vyřešené incidenty, o nichž musí další
     zasahující vědět, s odkazy. -->

- [incident, stav a co zbývá]

## Probíhající nebo plánované změny

<!-- Rozpracovaná nasazení, migrace, údržbová okna nebo experimenty,
     které mohou vyvolat upozornění. -->

## Hlučná nebo nespolehlivá upozornění

<!-- Upozornění, která se spustila, a co skutečně znamenala, aby
     dalšího člověka nezavedla. Uveďte dočasná ztišení a jejich konec. -->

## Na co dát pozor

<!-- Metriky nebo systémy vyvíjející se znepokojivým směrem. -->

## Čekající navazující úkoly

<!-- Úkoly předané další směně s odkazy na tikety. -->

## Poznámky

<!-- Cokoli dalšího užitečného: zvláštnosti přístupu, problémy dodavatelů, kontext. -->
```

## Žádost o změnu (pro regulované řízení změn)

```markdown
# Žádost o změnu: [Název změny]

- ID změny: [ID]
- Žadatel: [jméno]
- Datum podání: [RRRR-MM-DD]
- Typ: [Standardní | Běžná | Nouzová]
- Priorita: [Nízká | Střední | Vysoká]
- Stav: [Podáno | Schváleno | Zamítnuto | Implementováno | Uzavřeno]

## Popis změny

<!-- Co se mění a proč. Odkažte na tiket nebo požadavek. -->

## Dotčené systémy a komponenty

<!-- Zasažené služby, data, prostředí a uživatelé. -->

## Zdůvodnění a obchodní dopad

<!-- Důvod změny a dopad toho, že se neprovede. -->

## Posouzení rizik

- Úroveň rizika: [Nízká | Střední | Vysoká]
- Možný dopad, když změna selže: [popis]
- Dopad na bezpečnost, soukromí nebo compliance: [popis]

## Plán implementace

<!-- Seřazené kroky, odpovědné strany a načasování. -->

## Plán testování a ověření

<!-- Jak se úspěch ověří před změnou i po ní. -->

## Plán ústupu / návratu

<!-- Jak změnu vrátit, když selže, a doba obnovy. -->

## Harmonogram

- Navrhované okno: [začátek a konec s časovým pásmem]
- Očekávaný výpadek: [doba trvání nebo žádný]

## Schválení

| Role | Jméno | Rozhodnutí | Datum |
|------|------|----------|------|
| Vlastník změny | [jméno] | [schválit/zamítnout] | [datum] |
| Technický recenzent | [jméno] | [schválit/zamítnout] | [datum] |
| Poradní komise pro změny | [jméno] | [schválit/zamítnout] | [datum] |

## Přezkum po implementaci

<!-- Výsledek, problémy, na které se narazilo, a zda byl potřeba ústup. -->
```

## Osnova posouzení vlivu na ochranu osobních údajů (DPIA)

```markdown
# Posouzení vlivu na ochranu osobních údajů: [Název činnosti zpracování]

- Posuzovatel: [jméno]
- Datum: [RRRR-MM-DD]
- Recenzenti: [pověřenec / kontakt pro soukromí]
- Stav: [Koncept | Přezkoumáno | Schváleno]

## 1. Popis zpracování

<!-- Které osobní údaje se zpracovávají, jak, kým a za jakým účelem.
     Zahrňte datové toky od sběru po smazání. -->

- Subjekty údajů: [o kom data jsou]
- Kategorie údajů: [druhy osobních údajů, uveďte zvláštní kategorie]
- Účely: [proč se data zpracovávají]
- Příjemci a zpracovatelé: [kdo data dostává nebo s nimi nakládá]
- Doba uchování: [jak dlouho se data drží a jak se mažou]
- Přenosy do zahraničí: [cíle a mechanismus přenosu]

## 2. Nezbytnost a přiměřenost

<!-- Je zpracování pro daný účel nezbytné? Je to nejméně zasahující
     možnost? Jaký je zákonný základ nebo oprávnění? -->

- Zákonný základ / oprávnění: [základ pro každý účel]
- Minimalizace dat: [proč je každé pole nezbytné]
- Zdůvodnění přesnosti a uchování: [poznámky]
- Jak jsou podporována práva subjektů údajů: [přístup, výmaz apod.]

## 3. Konzultace

<!-- Konzultované zainteresované strany a případně subjekty údajů. -->

## 4. Rizika pro jednotlivce

<!-- Identifikujte rizika pro soukromí a každé ohodnoťte. -->

| Riziko pro jednotlivce | Pravděpodobnost | Závažnost | Celkem |
|---------------------|-----------|----------|---------|
| [např. neoprávněný přístup k citlivým datům] | [N/S/V] | [N/S/V] | [hodnocení] |

## 5. Opatření ke snížení rizika

<!-- U každého rizika zmírnění a zbytkové riziko po něm. -->

| Riziko | Opatření | Zbytkové riziko | Přijal |
|------|---------|---------------|-------------|
| [riziko] | [kontrola] | [N/S/V] | [jméno] |

## 6. Výsledek a schválení

- Zbytkové riziko přijatelné: [Ano | Ne]
- Opatření schválil: [jméno, role]
- Vyžadována konzultace s dozorovým úřadem: [Ano | Ne]
- Datum přezkumu: [RRRR-MM-DD]
```
