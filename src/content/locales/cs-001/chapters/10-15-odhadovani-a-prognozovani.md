# 10.15 Odhadování a prognózování

## Přehled a motivace

Každý softwarový tým dostává tutéž otázku: kdy to bude hotové? Za ní stojí [odhadování pracnosti vývoje softwaru](https://en.wikipedia.org/wiki/Software_development_effort_estimation), praxe předpovídání, kolik práce něco zabere, dříve než jste ji udělali. Je to jedna z nejtěžších věcí, které děláme, a jedna z těch, které se nejsnáze dělají špatně. Potíž je v tom, že software je práce objevování. Stavíte něco, co nikdy neexistovalo, a velká část toho, co se o problému dozvíte, se zviditelní až během stavby. Předpovídat pracnost učení se skutečně liší od předpovídání pracnosti opakování známého úkolu.

Proč to brát jako samostatnou disciplínu, a ne jako kout projektového řízení (kapitola 10.6)? Protože selhání jsou tak důsledná a tak drahá. Týmy se rutinně zavazují k jediným datům, pro která nemají doklady, a pak je hájí dlouho poté, co je realita popřela. Vedoucí si pletou odhad se slibem. Smlouvy zmrazí číslo vytvořené během jednoho odpoledne a lidi na něm drží rok. Výsledkem je pozdní dodání, erodovaná důvěra a kultura, kde nikdo neříká, co si skutečně myslí. Správně to udělat je méně o lepší matematice a víc o poctivosti: oddělit, co víte, od toho, v co doufáte, a nejistotu sdělovat jako nejistotu.

V podnikovém a státním prostředí sázky prudce rostou. Podniky financují portfolia provázaných iniciativ proti ročním rozpočtům a očekávají pevná čísla pro alokaci kapitálu (kapitola 10.1). Státy se veřejně zavazují podle rozpočtových pravidel, podepisují smlouvy s pevnou cenou a zodpovídají se zákonodárcům, když termín sklouzne. V obou světech je tlak na jediné sebejisté číslo obrovský a hluboká nejistota, která toto číslo činí nespolehlivým, nezmizí proto, že někdo důležitý chce jistotu. Tato kapitola obhajuje jiný postoj: odhadujte, když vám to pomůže rozhodnout, prognózujte z dokladů místo z optimismu a o rozpětí říkejte pravdu.

## Klíčové zásady

- **Odhad je předpověď, ne slib.** Držte ho odděleně od cílů a závazků.
- **Nejistota je skutečná, proto ji vyjadřujte.** Rozpětí s pravděpodobností poráží falešné jediné datum.
- **Minulost předpovídá budoucnost lépe než optimismus.** Upřednostňujte změřenou historii před čerstvými tipy.
- **Rozkládejte, abyste porozuměli, prognózujte, abyste se zavázali.** Malé plátky snižují riziko i potřebu odhadovat.
- **Přijměte vnější pohled.** Než uvěříte vnitřnímu příběhu, porovnejte s podobným minulým úsilím.
- **Prognózu průběžně obnovujte.** Předpověď učiněná jednou a nikdy neaktualizovaná je dekorace.
- **Odhadujte jen tehdy, když odpověď změní rozhodnutí.** Jinak je to plýtvání.

## Doporučení

### Oddělte odhad, cíl a závazek

Nejužitečnější tah celé kapitoly nic nestojí: držte tři pojmy odlišené. **Odhad** je vaše poctivá předpověď, jak dlouho něco potrvá, s připojenou nejistotou. **Cíl** je obchodní záměr, který byste rádi trefili, například spuštění na veletrhu nebo regulatorní termín. **Závazek** je slib, který dáváte někomu jinému a míníte ho dodržet. To jsou tři různé věci a jejich slití je cestou, jak si projekty začínají lhát. Když vedoucí uslyší „asi tři až pět měsíců“ a zapíše „tři měsíce“ a obchodní tým zákazníkovi slíbí „dvanáct týdnů“, z odhadu se potichu stal závazek, aniž kdo rozhodl přijmout riziko.

Pokaždé řekněte, který z nich dáváte. Zeptá-li se někdo na datum, odpovězte odhadem vyjádřeným jako rozpětí, pak nechte byznys stanovit proti němu cíl a záměrně rozhodnout, k čemu se zavázat. Závazek by měl být volbou učiněnou s otevřenýma očima, která zváží nejistotu odhadu proti nákladu nesplnění. Tato disciplína přímo souvisí s tím, jak vaše organizace činí a zaznamenává rozhodnutí (kapitola 1.5): závazek je rozhodnutí a zaslouží si přísnost rozhodnutí, ne kývnutí na chodbě.

### Pochopte, proč se odhady mýlí a kterým směrem

Softwarové odhady se nemýlí náhodně. Mýlí se předvídatelně a systematicky a znalost vzorce vám dovolí je opravit. Na začátku jakéhokoli úsilí sedíte uvnitř [kužele nejistoty](https://en.wikipedia.org/wiki/Cone_of_Uncertainty): na startu se váš odhad může snadno mýlit čtyřnásobně v obou směrech a rozpětí se zužuje teprve s tím, jak stavíte a učíte se. Zavázat se k přesnému číslu v širokém ústí kužele znamená zavázat se k údaji, který zatím nemůžete podpořit.

Na tuto strukturální nejistotu se vrství lidská zaujatost. [Plánovací klam](https://en.wikipedia.org/wiki/Planning_fallacy) je naše spolehlivá tendence podceňovat čas, náklady a riziko vlastních plánů a představovat si nejlepší případ. Vidíme šťastnou cestu, zapomeneme na přerušení, integrační překvapení a dny nemoci a vytvoříme číslo, které předpokládá, že se nic nepokazí. Obvyklou obrannou reakcí je vatování, ale vata přidaná od oka je jen druhý tip navršený na první a vyjedná se pryč, jakmile se harmonogramy utáhnou. Lékem není víc silné vůle, ale metoda. Předpovědi stavte na tom, jak dlouho podobná práce skutečně trvala, ne na tom, jak tato práce působí zevnitř.

### Používejte rozklad a odborný úsudek a znejte jejich meze

Pracovní techniky stojí za to znát i ohraničit. **Rozklad** rozbije velkou dodávku na menší kusy, o nichž umíte uvažovat, a kusy pak sečte. Pomáhá, protože lidé odhadují malé známé věci mnohem lépe než velké vágní a protože součet mnoha nezávislých položek dovolí některým nadhodnocením vyrušit některá podhodnocení. Jeho mezí je, že rozklad mine práci mezi krabičkami: integraci, koordinaci a úkoly, které jste si nevzpomněli uvést. **Odborný úsudek** a odhad podle **analogie** („je to jako modul reportingu, který jsme stavěli loni a trval dva měsíce“) jsou rychlé a často překvapivě dobré, ale dědí optimismus a slepá místa toho, kdo odhaduje.

U čehokoli, k čemu musíte dát číslo, upřednostněte [tříbodový odhad](https://en.wikipedia.org/wiki/Three-point_estimation), který žádá optimistický, nejpravděpodobnější a pesimistický údaj a kombinuje je, často jako vážený průměr PERT (optimistický plus čtyřikrát nejpravděpodobnější plus pesimistický, děleno šesti). Hodnotou není přesný vzorec. Je to, že tříbodový odhad vás nutí vyslovit nejistotu nahlas a vytvoří rozpětí místo falešného bodu. Metody relativní velikosti, jako **story pointy** a **velikosti triček** (malá, střední, velká, extra velká), obcházejí past předpovídání přesných hodin porovnáváním položek mezi sebou. Dobře fungují pro řazení a hrubou kapacitu, ale berte je jako vstupy prognózy, ne jako měnu. Body nejsou hodiny a násobení velocity body kvůli datu znovu zavádí každý problém, kterému se relativní velikost měla vyhnout.

### Prognózujte pravděpodobnostně z vlastních dat o toku

Tady je posun, který mění všechno: přestaňte se lidí ptát, jak dlouho práce potrvá, a začněte měřit, jak rychle váš tým skutečně práci dokončuje. Vaše dodávací pipeline (kapitola 11.2) už potřebná data vytváří. Sledujete-li [propustnost](https://en.wikipedia.org/wiki/Throughput), počet položek, které tým za týden dokončí, můžete budoucnost prognózovat z minulosti, ne z naděje. Tým, který za poslední tři měsíce uzavíral šest až jedenáct položek týdně, bude s vysokou pravděpodobností potřebovat zhruba čtyři až sedm týdnů na dokončení čtyřiceti zbývajících. Taková prognóza stojí na dokladech a každý týden se sama obnovuje, jak přicházejí nová data.

Přísná verze spouští simulaci metodou [Monte Carlo](https://en.wikipedia.org/wiki/Monte_Carlo_method): tisíckrát vzorkujte z historické týdenní propustnosti, abyste vytvořili rozdělení možných dat dokončení, a odpověď odečtěte jako pravděpodobnost. „S pravděpodobností 85 % skončíme do 14. března a s 50 % do 28. února“ je nesrovnatelně užitečnější a poctivější než „bude hotovo 1. března“. Tento přístup se přímo napojuje na teorii front (kapitola 11.3): doba průchodu se rovná rozpracované práci dělené propustností, takže tytéž metriky toku, které řídí, jak se práce pohybuje, řídí i to, kdy dorazí. Pravděpodobnostní prognóza potřebuje historii a rozumně stabilní proces, a právě proto odměňuje týmy, které drží práci malou a tok ustálený. Také potichu odstraní většinu odhadovacích obřadů, protože už nemusíte určovat velikost každé položky, abyste věděli, kdy dávka přistane.

### U velkých programů přijměte vnější pohled

U velkých, dlouhých a drahých programů mohou jednotlivé odhady a dokonce i prognózy toku klamat, protože nový program zatím nemá historii propustnosti a jeho vnitřní příběh je přesně tam, kde plánovací klam kouše nejtvrději. Protijedem je [prognóza podle referenční třídy](https://en.wikipedia.org/wiki/Reference_class_forecasting): najděte referenční třídu podobných dokončených úsilí, podívejte se, jak dlouho a kolik skutečně trvala, a svůj program do tohoto rozdělení umístěte dřív, než uvěříte vlastnímu plánu odspodu. Jestliže srovnatelné náhrady platforem ve vaší firmě překročily počáteční odhady v průměru o 60 %, je toto číslo lepším dokladem o té vaší než úhledný plán, který váš tým právě sestavil. Vnější pohled působí zchlazujícím dojmem a přesně v tom je jeho cena: působí proti optimismu, který nese každý čerstvý plán. Používejte ho při financování portfolia a rozpočtování megaprogramů (kapitola 10.1), kde se náklad systematického překročení měří v milionech a v důvěryhodnosti.

### Odhadujte méně díky menším plátkům a řaďte podle nákladů zpoždění

Někdy je správným množstvím odhadování téměř nula. Argument **#NoEstimates** ve svém rozumném jádru pozoruje, že nakrájíte-li práci na kusy tak malé, že každý zabere den nebo dva, přestane na odhadu jednotlivého kusu záležet. Prostě spočítáte propustnost a prognózujete z počtu. Jsou-li plátky stejnoměrné a malé, je propracované určování velikosti plýtváním: spotřebovává úsilí na přesnost, kterou prognóza nepotřebuje. Není to argument proti přemýšlení dopředu. Je to argument pro to, aby jednotlivé předpovědi byly levné tím, že jednotlivé kusy budou malé.

Rozhodnutí stále vyžaduje pořadí. Když nemůžete dělat všechno najednou, řaďte podle **nákladů zpoždění**: hodnoty, kterou ztrácíte za každou jednotku času, o kterou se daná práce opozdí. Funkce, která v příštím čtvrtletí odemkne velkou smlouvu, má vysoké náklady zpoždění a měla by přeskočit hezkou drobnost bez nich, i kdyby drobnost byla snazší. Vážit náklady zpoždění proti pracnosti (heuristika „vážené nejkratší práce napřed“ ze štíhlého myšlení) vám řekne, co dělat dál, mnohem spolehlivěji než backlog seřazený podle pocitu. Všimněte si, že to přerámuje celý rozhovor: místo „kdy bude hotovo všechno“, což zve k falešné přesnosti, se ptáte „co je nejcennější dokončit jako další“, na což skutečně umíte odpovědět.

## Kompromisy: výhody a nevýhody

| Přístup | Výhody | Nevýhody |
|---|---|---|
| **Odhad jediným datem** | Jednoduchý; to, co zainteresované strany chtějí | Přesně špatně; skrývá riziko; mimoděk se stává závazkem |
| **Tříbodový odhad a PERT** | Vynutí nejistotu ven; levný | Pořád tip; vzorec naznačuje falešnou přísnost |
| **Story pointy a velikosti triček** | Rychlé; dobré pro řazení a hrubou kapacitu | Nejsou to hodiny; matematika velocity vrací jediná data zadními vrátky |
| **Pravděpodobnostní prognóza toku** | Opřená o doklady; sama se obnovuje; poctivá rozpětí | Potřebuje historii a stabilní tok; vypadá méně „jistě“ |
| **Prognóza podle referenční třídy** | Opravuje optimismus velkých programů | Potřebuje srovnatelná minulá úsilí; poslech zchlazuje |
| **#NoEstimates (malé plátky)** | Odstraňuje plýtvání; prognóza počítáním | Potřebuje disciplinované krájení; znepokojuje financující, kteří chtějí číslo |

Ústředním napětím je **jistota, kterou lidé chtějí, proti poctivosti, kterou práce vyžaduje**. Financující, vedoucí, smlouvy a zákonodárci žádají pevné jediné datum, protože jediné datum se snadno rozpočtuje, slibuje a hájí. Software jen zřídka takové snese. Napětí neřešte vymýšlením jistoty ani odmítnutím odpovědi, ale odpovědí v měně pravděpodobnosti: rozpětím s úrovněmi spolehlivosti, které se obnovuje, jak přicházejí doklady. Spojte to s malými plátky, aby raná skutečná dodání nahradila vzdálená imaginární jako to, čemu lidé věří. Předvedený přírůstek má větší cenu než jakýkoli odhad.

## Otázky k diskusi s týmem

1. **Když se vás někdo ptá na datum, dáváte odhad, cíl, nebo závazek a ví to každý v místnosti?** Tato otázka předchází nejvíc škodám za nejmenší úsilí. Ve většině organizací se všechny tři slijí v jedno číslo v okamžiku, kdy opustí ústa týmu, a nikdo nerozhodl přijmout riziko, že se z předpovědi stal slib. Přineste skutečný příklad: vezměte poslední závazný termín a vystopujte ho zpět k rozhovoru, kde poprvé zazněl, a ptejte se, zda to kdy bylo víc než nadějný tip v obleku. Odpověď by měla natrvalo změnit váš jazyk, aby odhady odcházely jako rozpětí, cíle byly pojmenované jako obchodní přání a závazky se činily záměrně se zváženou a jako rozhodnutí zaznamenanou nejistotou (kapitola 1.5). Nedokáže-li tým ukázat, kde byl závazek vědomě přijat, dáváte sliby omylem.

2. **Mohli byste příští vydání prognózovat ze změřené propustnosti místo z čerstvých odhadů a co vám brání?** Většina týmů už má data, aby na „kdy to bude hotové“ odpověděla empiricky, a ta leží nevyužitá v nástroji, který sleduje jejich práci. Víte-li, kolik položek tým za poslední čtvrtletí týdně dokončil, můžete simulovat rozdělení dat dokončení a uvést pravděpodobnost místo přání. Přineste skutečnou historii propustnosti a počet zbývajících položek a porovnejte prognózu z toku s datem, které tým odhadl od oka; rozdíl bývá poučný. Brání-li vám to, že jsou položky divoce různě velké nebo tok nepravidelný, je i to nález, protože nestabilní tok je problém dodávání, který stojí za opravu tak jako tak (kapitoly 11.2, 11.3). Přechod od odhadování k měření je často méně změnou nástrojů a víc rozhodnutím věřit vlastní historii víc než vlastnímu optimismu.

3. **Zaujali jste u svého největšího současného programu vnější pohled, nebo jste jen postavili vnitřní plán?** Velké programy jsou místem, kde se optimismus skládá do drahých překročení a kde je sebejistý plán odspodu nejsvůdnější a nejméně spolehlivý. Disciplínou je pojmenovat referenční třídu podobných dokončených úsilí uvnitř organizace nebo mimo ni, zjistit, co skutečně stála a jak dlouho skutečně trvala, a poctivě umístit svůj program v tomto rozdělení, než budete hájit vlastní čísla. Přineste data: jak srovnatelné iniciativy u vás překročily první odhady a předpokládá váš současný plán potichu, že všechny porazíte? Pokud ano, sázíte na to, že jste výjimeční, a to je sázka, kterou základní četnosti spolehlivě prohrávají. Vnější pohled udělá vaši prognózu méně lichotivou a mnohem obhajitelnější před financujícími a auditory, kteří si číslo, které jste dali, budou pamatovat (kapitola 10.1).

4. **Když financující, smlouva nebo zákonodárce požaduje jedno pevné datum, jak odpovíte, aniž byste lhali nebo odmítli?** Tady je tlak nejzuřivější a tady se poctivé týmy nejčastěji poddají, protože „70 % do září“ zní vyhýbavě vedle sebejistého „září“ od konkurenta. U velké organizace se sázky násobí: jedno pevné datum se šíří do rozpočtů, závislých programů a veřejných slibů, takže číslo zvolené pro pohodlí se stane systémovým závazkem, jakmile sklouzne. Přineste jazyk, který skutečně chcete použít, rozpracovaný příklad rozpětí s úrovněmi spolehlivosti a malý raný přírůstek, k němuž se můžete pevně zavázat, zatímco pozdější rozsah necháte jako financované rozpětí. Protilehlý ohled je skutečný, protože některé termíny (regulatorní přechod, spuštění na veletrhu) jsou opravdu pevné, a správným tahem je pak zafixovat datum a nechat pružit rozsah, ne předstírat, že pracnost je jistá. V podnikovém a státním prostředí to navažte na tvar smlouvy: modulární dohoda financovaná po přírůstcích vám dovolí se poctivě zavázat k hodnotnému jádru, zatímco jediná smlouva s pevnou cenou a rozsahem ukotvená ke vzdálenému milníku vynucuje právě tu falešnou jistotu, která plodí překročení a titulek.

5. **Jak váš tým rozhoduje, co stavět dál, a změnilo by pořadí výslovné řazení podle nákladů zpoždění?** Většina backlogů je seřazená směsí pocitu, toho, kdo křičel nejhlasitěji, a hrubé pracnosti, což potichu optimalizuje pro snadná vítězství místo pro cenná. Náklady zpoždění, hodnota, kterou ztrácíte za každou jednotku času zpoždění práce, přerámují otázku z „kdy bude hotovo všechno“ na „co je nejcennější dokončit jako další“, na což skutečně můžete odpovědět z dokladů. Přineste tři nebo čtyři skutečné položky backlogu s poctivým odhadem hodnoty, kterou každá odemyká, a toho, kdy tato hodnota vyprší, pak je seřaďte podle hodnoty ztracené za týden proti pracnosti a porovnejte pořadí se současným plánem; přeřazení bývá překvapivé a těžko se s ním polemizuje. Protilehlým ohledem je, že náklady zpoždění jsou samy odhadem a může je ohýbat ten, kdo chce svou položku první, proto jmenujte, kdo čísla vlastní a jak se zpochybňují. U podnikového portfolia nebo státního programu vám tato disciplína dovolí obhájit řazení před zainteresovanými stranami, z nichž každá věří, že její iniciativa má jít první, protože pořadí stojí na uvedené hodnotě, ne na politice.

6. **Kdo prognózu obnovuje, jak často a kdo odpovídá za to, že se při jejím posunu jedná?** Předpověď učiněná jednou při zahájení a nikdy neprohlédnutá je dekorace a nejdražší skluzy jsou ty, které by živá prognóza ukázala měsíce předtím, než je termín učinil nepopiratelnými. U velkého týmu selhání zřídka spočívá v nepřítomnosti dat a obvykle v nepřítomnosti trvalého rytmu a jmenovaného vlastníka: propustnost se posouvá, rozdělení dat dokončení se sune doprava a nikdo, jehož prací je si toho všimnout, se nedívá. Přineste skutečný rytmus obnovování prognóz (nebo přiznejte, že žádný není), poslední případ, kdy prognóza změnila rozhodnutí, a posun, který jste viděli od stanovení současného závazku. Protilehlým ohledem je únava z prognóz, protože příliš hlučné obnovování zve ke zmítání a eroduje důvěru, proto se shodněte na rozumném intervalu a prahu, který spouští eskalaci, místo abyste reagovali na každé zakolísání. V podnikovém a státním kontextu to napojte na dohled: informujte správní orgány o aktualizovaném pravděpodobnostním rozpětí v pevném harmonogramu, aby skluz vyplul jako řízená nová prognóza, na niž vedení může reagovat, ne jako překvapení odhalené na milníku.

## Pohled podle sektoru

**Startup.** Odhadovací obřady vynechejte téměř úplně. Nakrájejte práci na jednodenní až dvoudenní kusy, spočítejte, co každý týden dokončíte, a zakladatelům a investorům uvádějte zužující se rozpětí místo hrdinského jediného data. Vaše historie je krátká a proces kolísavý, proto se opírejte o kužel nejistoty jako o poctivé vysvětlení, ne výmluvu, a prognózu každý pátek obnovte, jak se obraz zaostřuje.

**Malá firma.** Nemáte specialistu na odhady ani chuť na schůzky o velikostech, proto nechte práci udělat nástroje, které už provozujete: většina sledovačů úkolů dává propustnost zdarma a lehká prognóza z ní poráží hádaný termín. Odolejte nutkání koupit těžký plánovací software, který neobsadíte; prostý týdenní počet dokončených položek a obyčejné rozpětí odpoví na „kdy to bude hotové“ dost dobře pro závazky, které zákazníkům skutečně dáváte.

**Podnik.** Problémem je konzistence napříč mnoha týmy, které financují portfolio proti ročnímu kapitálovému cyklu (kapitola 10.1). Standardizujte rozpětí s úrovněmi spolehlivosti místo jediných dat, u velkých programů vyžadujte srovnání s referenční třídou a zaveďte metriky toku, aby tipy během čtvrtletí ustoupily prognózám z propustnosti. Odhadování spravujte jako sdílenou praxi s jasnými definicemi odhadu, cíle a závazku, aby číslo vytvořené v jedné divizi znamenalo totéž, když dorazí na představenstvo.

**Státní správa.** Všechno utvářejí pravidla zadávání zakázek a veřejná odpovědnost. Zmeškaný veřejný termín se stane titulkem a auditním nálezem, proto upřednostněte modulární smlouvy financované po přírůstcích před jediným závazkem s pevnou cenou a rozsahem ukotveným ke vzdálenému milníku. Dozorové orgány informujte pravděpodobnostními prognózami a doklady z referenčních tříd srozumitelným jazykem, poctivě zveřejňujte úrovně spolehlivosti a nechte předvedené funkční přírůstky stát se důkazem, kterému veřejnost a auditoři věří víc než podpisu dodavatele na optimistickém plánu.

## Příklady

**Startup.** Devítičlenný startup chystající demo pro kolo Series A potřebuje vědět, zda bude klíčová integrace hotová. Místo aby nechal zakladatele slíbit investorům datum, vedoucí uvede odhad jako rozpětí a vysvětlí kužel nejistoty za ním. Tým uzavíral pět až devět položek backlogu týdně, proto spustí rychlou prognózu Monte Carlo na zbývající práci a ohlásí „80% pravděpodobnost do třetího týdne čtvrtletí, padesát na padesát o týden dřív“. Integraci nakrájí na dvoudenní kusy, aby na jednotlivém odhadu moc nezáleželo, řadí podle nákladů zpoždění, aby nejdřív postavil cestu viditelnou pro investory, a prognózu každý pátek obnoví. Investoři dostanou poctivou zužující se projekci místo sebejistého čísla, které by sklouzlo.

**Podnik.** Maloobchodník nahrazující platformu pro správu objednávek musí program financovat ročním kapitálovým cyklem, který vyžaduje číslo. Programová kancelář odolá nutkání hájit úhledný plán odspodu a místo toho postaví referenční třídu ze tří srovnatelných náhrad platforem, dvou interních a jedné veřejně zdokumentované, které překročily počáteční odhady o 50 až 80 %. Financují proti údaji z vnějšího pohledu, harmonogram vyjádří jako pravděpodobnostní rozpětí místo pevného spuštění a od prvního dodávajícího týmu zavedou metriky toku, takže do čtvrtletí tip nahradí prognóza z propustnosti obnovovaná měsíčně. Když jeden proud běží do horka, nová prognóza to ukáže brzy a vedení převáží, místo aby skluz objevilo na termínu.

**Státní správa.** Úřad modernizující systém dávek pracuje pod rozpočtovými pravidly a veřejným dohledem, kde je zmeškané veřejné datum titulkem. Místo jediné smlouvy s pevnou cenou a rozsahem ukotvené k jednomu vzdálenému milníku nakupuje modulární přírůstky a veřejně se zavazuje k hodnotnému jádru dodanému brzy, přičemž pozdější rozsah vyjadřuje jako financované rozpětí, ne slib. Vedoucí programu informují dozorové orgány pravděpodobnostními prognózami a srovnáním s referenčními třídami a úrovně spolehlivosti vysvětlují srozumitelně, takže „70 % do září“ se chápe právě jako to. Předvedené funkční přírůstky se stanou důkazem, kterému veřejnost věří, a ten je pevnější než jakýkoli odhad, který by dodavatel mohl podepsat.

## Obchodní zdůvodnění: motivace, ROI a TCO

Výnosu poctivého odhadování a prognózování vévodí předejitá katastrofa. Velká softwarová úsilí překračují rozpočet nebo selhávají mnohem častěji, než trefí původní pevný plán, a ztráty se skládají: utopené náklady, ušlá hodnota z pozdního dodání, nouzové výdaje na nápravu a eroze důvěry, která následuje po porušeném veřejném závazku. Zdejší praxe (oddělit odhad od závazku, prognózovat ze skutečné propustnosti, přijmout vnější pohled u velkých programů) jsou ty, které program z této křivky selhání přesouvají. Nekupujete si přesnější křišťálovou kouli. Kupujete si ranější a pravdivější informaci o tom, kde stojíte, a ta vám dovolí opravovat, dokud je oprava levná.

Z hlediska celkových nákladů vlastnictví přechod od odhadovacích obřadů ke změřené prognóze obvykle náklady snižuje, místo aby je zvyšoval. Propracované odhadování předem je drahé na výrobu a rozpadá se v okamžiku, kdy začne práce, zatímco prognóza z propustnosti je téměř zdarma, jakmile dodávací pipeline data vydává. Oba extrémy stojí peníze: přeodhadování (nekonečné schůzky o velikosti vyrábějící přesnost, kterou nikdo nevyužije) i nedostatečné prognózování (zavázat se naslepo a zaplatit překročení později). Chcete-li přesvědčit vedení, položte plně zatížené náklady posledního velkého překročení vedle téměř nulových nákladů sledování propustnosti a uvádění rozpětí a ukažte, jak by prognóza z vnějšího pohledu hned od začátku stanovila financovatelné očekávání.

## Antivzory a úskalí

- **Závazky jediným datem:** rozpětí stlačené do jednoho čísla a pak hájené i proti dokladům.
- **Praní odhadů:** nadějný tip předávaný po linii nahoru, dokud neztvrdne ve smluvní slib.
- **Velocity jako stroj na harmonogramy:** násobit story pointy velocity a vyrábět přesné datum.
- **Vatování od oka:** druhý tip navršený na první a pod tlakem vyjednaný pryč.
- **Jen vnitřní pohled:** věřit čerstvému plánu odspodu a ignorovat, jak dlouho podobné programy skutečně trvaly.
- **Odhadovat všechno:** určovat velikost drobných stejnoměrných plátků, jejichž jednotlivé odhady nezmění žádné rozhodnutí.
- **Zmrazené prognózy:** předpověď učiněná jednou při zahájení a neaktualizovaná, jak přichází realita.
- **Divadlo přesnosti:** uvádět hodiny na dvě desetinná místa v širokém ústí kužele nejistoty.

## Model zralosti

- **Úroveň 1, Zahájení:** Odhady jsou jediná data vyrobená pocitem a brané jako sliby; odhad, cíl a závazek se nerozlišují; prognózování je reaktivní a ad hoc; překročení všechny překvapí a svalují se na tým.
- **Úroveň 2, Rozvoj:** Existuje nějaké strukturované odhadování (rozklad, story pointy, tříbodové údaje), ale praxe se mezi týmy liší; odhady jsou stále hlavně jediná čísla; velocity se používá k projekci dat; prognózy se dělají jednou při zahájení a zřídka se revidují.
- **Úroveň 3, Standardizace:** Zdokumentovaný standard se vynucuje v celé organizaci: odhady se vyjadřují jako rozpětí s uvedenou nejistotou, odhad, cíl a závazek se z definice drží odlišné, týmy sledují propustnost a prognózu obnovují ve stanoveném rytmu a velké programy musejí používat srovnání s referenčními třídami.
- **Úroveň 4, Řízení:** Praxe se měří a řídí daty. Přesnost prognóz se sleduje proti skutečným výsledkům a kontroluje se kalibrace, takže můžete říct, zda vaše data „80 % do“ skutečně vyjdou osmkrát z deseti; udržují se základní hodnoty propustnosti a doby cyklu; náklady zpoždění se kvantifikují; posun prognóz se sleduje proti prahům a spouští eskalaci; závazky se činí proti dokladům, ne proti optimismu.
- **Úroveň 5, Orchestrace:** Pravděpodobnostní prognózování z dat o toku je průběžné a důvěryhodné, protože historie kalibrace prokázala jeho poctivost; závazky jsou záměrná rozhodnutí vážící spolehlivost proti nákladům; práce se krájí natolik drobně, že odhadování je minimální a pořadí určují náklady zpoždění; odhadování je integrované s financováním portfolia a plánováním rizik a organizace rutinně mění rozsah a převažuje, jak se prognózy posouvají, a plán přizpůsobuje dokladům, místo aby hájila původní číslo.

## Náměty k diskusi

1. Co by se ve vaší organizaci změnilo, kdyby každý odhad musel odcházet z týmu jako rozpětí s úrovní spolehlivosti a jediná data byla zakázána?
2. Kde vynakládáte úsilí na odhadování práce, která je už tak malá a stejnoměrná, že ji lze prognózovat počítáním?
3. Kdybyste poslední dvě čtvrtletí propustnosti vložili do simulace Monte Carlo, souhlasila by prognóza s daty, k nimž jste se skutečně zavázali?
4. Jaká je u vašeho největšího programu poctivá referenční třída a jak ostře základní četnost odporuje vašemu současnému plánu?
5. Jak váš tým dnes rozhoduje o pořadí a změnilo by výslovné řazení podle nákladů zpoždění to, co budete stavět dál?
6. Když se ve vaší organizaci přijme závazek, zaznamená se nejistota jako součást rozhodnutí, nebo zmizí, jakmile se zapíše datum?

## Hlavní poznatky

- **Odhad, cíl a závazek** držte odlišené; jejich slití je cestou, jak si projekty začínají lhát.
- Odhady se systematicky mýlí známými směry: **kužel nejistoty** rozšiřuje ranou práci a **plánovací klam** dělá z optimismu výchozí stav.
- Před čerstvými tipy upřednostněte **pravděpodobnostní prognózu ze změřené propustnosti**; uvádějte rozpětí a úrovně spolehlivosti a prognózu průběžně obnovujte.
- U velkých programů, kde je optimismus nejdražší, přijměte **vnější pohled** prognózou podle referenční třídy (kapitola 10.1).
- **Krájejte drobně**, aby na jednotlivých odhadech přestalo záležet, a **řaďte podle nákladů zpoždění**, ne podle pocitu.
- Odhadujte, jen když to změní rozhodnutí; jinak je to plýtvání. Viz kapitoly 10.6 (projektové řízení), 11.2 (dodávání), 11.3 (teorie front) a 1.5 (rozhodování a správa).

## Reference a další četba

- Steve McConnell, *Software Estimation: Demystifying the Black Art*.
- Daniel Vacanti, *Actionable Agile Metrics for Predictability* and *When Will It Be Done?* (probabilistic forecasting from flow data).
- Troy Magennis, *Forecasting and Simulating Software Development Projects* (Monte Carlo methods).
- Bent Flyvbjerg and Dan Gardner, *How Big Things Get Done* (reference class forecasting and megaprojects).
- Daniel Kahneman, *Thinking, Fast and Slow* (the planning fallacy and the outside view).
- Donald Reinertsen, *The Principles of Product Development Flow* (cost of delay and queue economics).
- Vasco Duarte, *NoEstimates: How to Measure Project Progress Without Estimating*.
- Frederick Brooks, *The Mythical Man-Month* (why software schedules go wrong).
- Todd Little, "Schedule Estimation and Uncertainty Surrounding the Cone of Uncertainty" (*IEEE Software*, 2006).
