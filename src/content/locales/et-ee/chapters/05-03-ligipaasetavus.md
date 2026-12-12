# 5.3 Ligipääsetavus

## Ülevaade ja motivatsioon

[Ligipääsetavus](https://en.wikipedia.org/wiki/Accessibility) (sageli lühendatud „a11y“) on praktika ehitada tarkvara, mida puudega inimesed saavad tajuda, mõista, selles navigeerida ja seda kasutada. See hõlmab inimesi, kes on pimedad või halva nägemisega, kurdid või halvasti kuulvad, kellel on motoorsed häired, kognitiivsed või õpiraskused ning kes puutuvad kokku ajutiste või olukorrast tulenevate piirangutega, nagu murtud käsi, särav päikesevalgus või lärmakas ruum. Umbes igal viiendal inimesel on puue ja igaüks saab ligipääsetavast disainist mingil hetkel kasu. See ei ole niši kohandus. See on kvaliteedi lähtetase.

Suurte meeskondade jaoks tuleb ligipääsetavus ehitada süsteemi, mitte jätta üksikisikute heade kavatsuste hooleks. Kui paljud meeskonnad tarnivad ühte toote, võib üksainus ligipääsmatu komponent (sildita vormiväli, ainult värviga olekunäitaja, klaviatuurilõks modaalaknas) lukustada puudega kasutajad välja kogu teekonnast. Ligipääsetavuse ehitamine jagatud komponentidesse, disainitokenitesse, testimistorustikesse ja valmisoleku definitsioonidesse on ainus viis muuta see mastaabis töökindlaks. Selle järelpaigaldamine tagantjärele on kallis ja veaohtlik. Sissekavandamine on odav ja vastupidav.

Riigi jaoks on ligipääsetavus õiguslik nõue ja kodanikukohustus, mitte kena lisa. Avalikud teenused peavad teenindama iga avalikkuse liiget ja puudega kodanikel pole sageli alternatiivset pakkujat: kui valitsuse veebileht on ligipääsmatu, ei saa nad oma toetust, litsentsi ega häält muul viisil. Seadused ja standardid üle maailma teevad ligipääsetavuse avalik-õiguslikele asutustele kohustuslikuks ja üha enam ka erasektorile. See peatükk käsitleb ligipääsetavust kolme asjana korraga: õigusliku kohustuse, eetilise kohustuse ja lihtsalt hea disainina.

*Vt ka:* peatükk 5.2 (UI disain ja disainisüsteemid), peatükk 5.6 (esirakenduse inseneeria) ja peatükk 5.1 (UX-i alused).

## Põhiprintsiibid

- Ligipääsetavus on kvaliteediatribuudi lähtetase, nagu turve ja jõudlus, mitte valikuline funktsioon.
- POUR-printsiibid: liidesed peavad olema tajutavad (Perceivable), kasutatavad (Operable), arusaadavad (Understandable) ja töökindlad (Robust).
- Esmalt [semantiline HTML](https://en.wikipedia.org/wiki/Semantic_HTML); kasutage [ARIA-t](https://en.wikipedia.org/wiki/WAI-ARIA) ainult tõeliste lünkade täitmiseks, mitte kunagi natiivsete elementide asendajana.
- Kõik, mida saab hiirega kasutada, peab olema kasutatav ainult klaviatuuriga.
- Ärge edastage teavet ainult värvi, kuju või asukohaga.
- Automaattööriistad tabavad ainult osa probleemidest; käsitsi ja [abitehnoloogia](https://en.wikipedia.org/wiki/Assistive_technology) testimine on hädavajalik.
- Ligipääsetav disain on parem disain kõigile (["äärekivi-lõike efekt"](https://en.wikipedia.org/wiki/Curb_cut), kus puudega inimestele ehitatud funktsioonid kasustavad kõiki kasutajaid).
- Kavandage ja testige puudega inimestega, mitte ainult nende jaoks.

## Soovitused

### Kavandage ja ehitage WCAG järgi, sihtides kehtivat standardit

[Web Content Accessibility Guidelines](https://en.wikipedia.org/wiki/Web_Content_Accessibility_Guidelines) (WCAG) on rahvusvaheline viide. WCAG 2.1 ja 2.2 on korrastatud nelja POUR-printsiibi alla, testitavate edukriteeriumidega vastavustasemetel A, AA ja AAA. Sihtige tase AA oma lähtetasemena; sellele viitab enamik seadusi. WCAG 2.2 lisab kriteeriume fookuse nähtavuse, sihtmärgi suuruse ja kognitiivse koormuse vähendamise kohta. WCAG 3.0 on kerkiv järeltulija, teisiti struktureeritud ja alles arenduses. Hoidke sellel silma peal, kuid ehitage täna 2.2 AA järgi. Käsitlege juhiseid põrandana, mitte laena: kõigi kriteeriumide läbimine ei garanteeri tõeliselt kasutatavat kogemust.

### Kasutage semantilist HTML-i ja õiget ARIA-t

Natiivsed HTML-elemendid (nupud, lingid, vormi juhtelemendid, pealkirjad, loendid, maamärgid) tulevad sisseehitatud ligipääsetavuse semantika, klaviatuurikäitumise ja abitehnoloogia toega. Kasutage neid esmalt. Haarake ARIA (Accessible Rich Internet Applications) rollide, olekute ja atribuutide järele ainult kohandatud vidinate kirjeldamiseks, mida HTML väljendada ei suuda, ja järgige ARIA Authoring Practices'it. ARIA esimene reegel on lihtne: ärge kasutage ARIA-t, kui natiivne element sobib. Vale ARIA on hullem kui mitte ühtegi: see eksitab aktiivselt [ekraanilugejaid](https://en.wikipedia.org/wiki/Screen_reader). Andke lehele loogiline pealkirjastruktuur, tähenduslikud sildid, piltidele alternatiivtekst, meediale subtiitrid ja transkriptsioonid ning programmeeritav seos iga sildi ja selle juhtelemendi vahel.

### Garanteerige klaviatuuri ja abitehnoloogia kasutatavus

Iga interaktiivne element peab olema ligipääsetav ja kasutatav ainult klaviatuuriga, loogilises järjekorras, selgelt nähtava fookusnäitajaga. Vältige klaviatuurilõkse. Hallake fookust tahtlikult, kui sisu muutub: viige fookus dialoogile, kui see avaneb, tagastage see, kui dialoog sulgub, ja teatage dünaamilistest uuendustest elavate piirkondade kaudu. Testige päris abitehnoloogiatega, sealhulgas ekraanilugejatega töölaual ja mobiilis, ekraani suurendamisega, häälkontrolliga ja lülitusligipääsuga. Ja austage kasutaja eelistusi, nagu vähendatud liikumine ja suurendatud kontrast.

### Testige automaattööriistade, käsitsi ülevaatuse ja päris kasutajatega

Automaatsed ligipääsetavuse skannerid on väärtuslikud ja need peaksid töötama torustikus igal muudatusel. Kuid uuringud näitavad järjekindlalt, et need tabavad ainult vähemuse päris probleemidest, umbes kolmandiku. Ülejäänu vajab inimlikku otsustust: klaviatuuriläbikäike, ekraanilugeja testimist, kontrastikontrolle ja küsimist, kas sisu on tegelikult arusaadav. Kõige olulisem: kaasake puudega inimesi kasutatavuse testimisse. Ehitage ligipääsetavuse vastuvõtukriteeriumid valmisoleku definitsiooni, et probleemid tabatakse loo kaupa, mitte väljalaskeeelses auditis.

### Tehke ligipääsetavus organisatsiooniliseks, mitte kangelaslikuks

Küpsetage ligipääsetavus disainisüsteemi, et komponendid tarnitaks vaikimisi ligipääsetavana. Pakkuge koolitust, et disainerid, insenerid, sisuautorid ja tootejuhid teaksid igaüks, mille eest nad vastutavad. Looge ligipääsetavuse standard, omanik või tippkeskus ja parandusprotsess. Avaldage ligipääsetavuse avaldus ja andke kasutajatele viis barjääridest teatamiseks. Ja hankige ligipääsetavalt: nõudke, et tarnijad ja kolmandate osapoolte komponendid vastaksid nõuetele ja esitaksid tõendeid (nagu ligipääsetavuse vastavusaruanne).

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Ehitage ligipääsetavus algusest peale sisse | Odavaim, vastupidav, parem kõigile | Nõuab ettetööna koolitust ja distsipliini |
| Järelpaigaldus / parandus hiljem | Lükkab vaeva edasi, vabastab kiire käivituse | Palju kallim, habras, vahepeal õiguslik kokkupuude |
| Ainult automaattestimine | Kiire, odav, tabab regressioone CI-s | Jätab märkamata ~kaks kolmandikku probleemidest; vale kindlustunne |
| Käsitsi + abitehnoloogia testimine | Tabab päris kasutatavuse barjääre | Aeglasem, vajab oskuslikke testijaid ja seadmeid |
| Testimine puudega kasutajatega | Põhitõde päris kogemusest | Värbamisvaev ja kulu, tuleb teha austavalt |

Keskne kompromiss on ettetööna distsipliin versus edasilükatud kulu. Sisse ehitatud ligipääsetavus on odav ja parandab kvaliteeti kõigile; õigusliku surve all järelpaigaldatud ligipääsetavus on kallis, mittetäielik ja stressirohke. Pikas perspektiivis ei ole „kiirusega“ võrreldes päris kompromissi: ligipääsmatu tarkvara lihtsalt ei tööta viiendikule teie kasutajatest. See on defekt, mitte kokkuhoid.

## Küsimused meeskonnaga arutamiseks

1. **Kas ligipääsetavuse regressioonid ebaõnnestuvad meie ehitusel nii nagu katkine test ja kui ei, siis miks mitte?** Automaatsed skannerid tabavad ainult umbes kolmandiku probleemidest, kuid need, mida nad tabavad (puuduvad sildid, kontrastirikked, sildita juhtelemendid), on CI-s odavad tabada ja väljalaskeeelses auditis kallid leida. Regressiooni käsitlemine ehitusveana on see, mis viib ligipääsetavuse kangelaslikust individuaalsest vaevast töökindla süsteemiomaduseni, mis on ainus asi, mis töötab, kui paljud meeskonnad tarnivad ühte toote. Otsustage, millised kontrollid on blokeerivad, millised nõuandvad ja kes saab rikke tühistada. Tooge koosolekule oma praegused skanneri tulemused ja valmisoleku definitsioon. Kui ligipääsetavuse kriteeriumid ei ole loo kaupa valmisoleku definitsiooni kirjutatud, jäetakse need hetkel, kui tähtaeg pingestub, tähelepanuta.

2. **Milline on meie reegel kohandatud vidinate jaoks ja kes vaatab ARIA enne tarnimist üle?** Natiivsed HTML-elemendid tulevad klaviatuurikäitumise ja abitehnoloogia toega tasuta ning vale ARIA on hullem kui mitte ühtegi, sest see eksitab aktiivselt ekraanilugejaid. Leppige kokku, et semantiline HTML on vaikeväärtus ja et iga kohandatud vidin (eritellimusel rippmenüü, kuupäevavalija või modaalaken) nõuab enne ühendamist klaviatuuri ja ekraanilugeja läbikäiku, järgides ARIA Authoring Practices'it. See loeb kõige rohkem interaktiivsete komponentide puhul, mida paljud meeskonnad taaskasutavad, sest üks katkine modaalaken klaviatuurilõksuga võib lukustada puudega kasutajad välja kogu teekonnast. Tooge nimekiri oma kohandatud vidinatest ja küsige, millised on testitud päris ekraanilugejaga. Kõik, mis pole, on jagatud koodi peidetud kohustused.

3. **Milline on meie poliitika ligipääsetavuse ülekatete suhtes ja kas keegi usub, et need on päris lahendus?** Ülekatteid turundatakse ühe rea skriptina, mis teeb saidi vastavaks, ning need on ahvatlevad, kui saabub õiguslik surve ja tähtaeg läheneb. Need ei anna tõelist vastavust, võivad halvendada abitehnoloogia kasutajate kogemust ja riigi jaoks jätavad need aluseks oleva õigusliku kohustuse täitmata. Otsustage selgesõnaliselt, et investeerite semantilisse märgistusse, klaviatuuritoesse ja testimisse puudega inimestega, mitte ei osta vidinat, mis probleemi üle lakib. Tooge ülekatte tellimuse kulu ja võrrelge seda ligipääsetavuse ühekordse sissekavandamisega oma komponentidesse ja torustikku. Selle varajane raamistamine väldib hilisemat paanilist hankeotsust, mis kulutab raha ja ei paranda midagi.

4. **Kas puudega inimesed on osa meie disainist ja testimisest või kavandame ikka välja mõeldud kasutajale?** Automaatsed skannerid ja isegi eksperdiauditid ütlevad teile, kas märgistus vastab; need ei ütle, kas pime kasutaja saab teie kassa tegelikult lõpetada või kas kognitiivse puudega inimene mõistab teie veateateid. Puudega osalejate kaasamine on ainus põhitõe allikas ja see muudab seda, mida ehitate, kuid see tõstatab päris küsimusi selle kohta, kuidas värbada õiglaselt, kuidas inimesi nende aja eest hüvitada ja kuidas vältida ühe osaleja käsitlemist kõigi puuete esindajana. Tooge oma praegune uuringute nimekiri, oma värbamise ja maksmise praktikad ja aus arv, mitu viimase aasta uuringut kaasas puudega osalejaid. Suure organisatsiooni jaoks on korduv paneel õiglase hüvitise ja katvusega üle nägemis-, kuulmis-, motoorsete ja kognitiivsete vajaduste see, mis muudab selle ühekordsest žestist usaldusväärseks sisendiks; riigis on teenindatava avalikkuse kaasamine sageli osa õiguslikust ja kodanikukohustusest, mitte valikuline kena lisa.

5. **Kui ostame või põimime kolmanda osapoole komponendi, kas nõuame ligipääsetavuse tõestust ja kes seda kontrollib?** Suur osa sellest, mis suures tootes tarnitakse, ei ole kirjutatud ettevõttesiseselt: kuupäevavalija teegist, maksevidin iframe'is, diagrammipakett, terve SaaS-moodul. Üksainus ligipääsmatu põimitud komponent võib kogu teekonna ebaõnnestuda, olenemata sellest, kui puhas on teie enda kood, ja kui see on juba külge ühendatud, on selle asendamine kallis. Otsustage, et ligipääsetavus on hankenõue, et tarnijad peavad esitama ligipääsetavuse vastavusaruande (dokument nagu VPAT, mis väidab, kuidas toode WCAG-le vastab) ja et keegi tehniline valideerib väite, mitte ei paiguta seda kausta. Tooge oma kolmanda osapoole komponentide inventuur ja küsige, millistel on kehtivad usutavad vastavuse tõendid. Ettevõtte ja riigi hangetes kirjutage WCAG 2.2 AA vastavus ja parandamisõigus lepingusse, sest enne allkirjastamist antud lubadus on palju odavam jõustada kui pärast käivitamist avastatud barjäär.

6. **Milline on meie sihttase vastavus, kes seda omab ja kuidas hoiame seda ajakohasena, kui standardid liiguvad?** WCAG 2.2 AA on tänane põrand ja enamik seadusi viitab sellele, kuid 2.2 lisas kriteeriume, mida paljud meeskonnad pole kasutusele võtnud, ja WCAG 3.0 on tulemas teistsuguse struktuuriga. Ilma nimetatud omanikuta standard triivib: erinevad meeskonnad sihivad erinevaid versioone, keegi ei jälgi vahet ja vastavus mädaneb vaikselt auditite vahel. Otsustage täpne versioon ja tase, mille järgi ehitate, kellel on volitus seda tõsta ja kuidas uued kriteeriumid jõuavad disainisüsteemi ja valmisoleku definitsiooni. Tooge oma praegu deklareeritud siht, tõendid selle kohta, kus meeskonnad seda tegelikult täidavad, ja lühike teekaart vahele jäetud 2.2 kriteeriumide kasutuselevõtuks. Suure või avaliku organisatsiooni jaoks on ligipääsetavuse omanik või tippkeskus, avaldatud ligipääsetavuse avaldus ja dokumenteeritud plaan järgmise standardiversiooni jaoks see, mis laseb teil reguleerijale või kohtule vastata tõenditega, mitte heade kavatsustega.

## Sektori vaade

**Idufirma.** Kiirus on siin teie kasuks, sest ligipääsetavus on odavaim, kui koodibaas on väike. Lisage automaatne skanner CI-sse ja klaviatuuriläbikäik oma tõmbetaotluse kontrollnimekirja esimesest sprindist ning toetuge semantilisele HTML-ile, et saaksite klaviatuuri ja ekraanilugeja toe tasuta. Jätke vahele ülekatted ja raske tööriistastik; tasu on, et kui kliendi hankemeeskond küsib müügi keskel vastavusaruannet, saate vastata päevadega, mitte kiirustades.

**Väikeettevõte.** Ilma ligipääsetavuse spetsialisti ja kitsa eelarvega ostke ligipääsetavust, mitte ehitage seda: valige platvorm, teema või komponenditeek, mis juba vastab ja seda ütleb, ning eelistage tarnijaid, kes avaldavad ligipääsetavuse avalduse. Katke kõrge väärtusega põhitõed ise tasuta tööriistade, ainult klaviatuuriga kontrollide, kontrastikontrolli ja selgete siltidega igal väljal, sest need tabavad rikkeid, mis kõige sagedamini kliente välistavad. Käsitlege valet või kasutamatut automatiseeritud voogu kui kaotatud klienti, sest väikeettevõte pakub harva abistatud kanalit, millele tagasi langeda.

**Suurettevõte.** Mastaabis on töö ligipääsetavuse muutmine süsteemiomaduseks üle paljude meeskondade. Tarnige ligipääsetavaid komponente vaikimisi disainisüsteemis, väravdage regressioone CI-s ja looge omanik või tippkeskus parandusprotsessi ning disaineritele, inseneridele ja sisuautoritele mõeldud koolitusega. Jälgige vastavust aja jooksul mõõdikuna, kirjutage WCAG vastavus hangetesse ja hallake kolmanda osapoole komponente portfellina, et üks põimitud vidin ei saaks vaikselt jagatud teekonda ebaõnnestuda.

**Riigisektor.** Ligipääsetavus on õiguslik mandaat ja kodanikukohustus, sest puudega kodanikel pole sageli alternatiivset pakkujat toetuse, litsentsi või hääle jaoks. Ehitage standardi järgi, millele teie jurisdiktsioon viitab (näiteks Section 508, EN 301 549 või Euroopa ligipääsetavuse akt, mis on kaardistatud WCAG 2.2 AA-le), avaldage ligipääsetavuse avaldus barjääridest teatamise teega ja testige teenindatava puudega avalikkusega. Lükake tagasi ülekatted tõelise vastavuse asendajana ning nõudke tarnijatelt usutavaid tõendeid ja parandamisõigust lepingus.

## Näited

**Idufirma.** Kolme inimesega idufirma, mis ehitab värbamistööriista, lisas ligipääsetavuse skanneri oma ehitusele ja kiire klaviatuuriläbikäigu oma tõmbetaotluse kontrollnimekirja kohe esimesest sprindist, põhjendades, et ligipääsetavana püsimine on odavam kui hilisem parandamine. Kui keskmise suurusega kliendi hankemeeskond küsis müügitsükli ajal ligipääsetavuse vastavusaruannet, kasutas idufirma juba semantilist HTML-i, sildistas iga välja ja omas nähtavat fookust kõikjal, nii et nad vastasid päevadega, mitte kiirustades. See valmidus võitis tehingu, mille konkurent samal nõudel kaotas.

**Suurettevõte.** Suur jaemüüja seisis silmitsi kollektiivhagiga, sest pimedad kliendid ei saanud ekraanilugejaga kassat lõpetada. Lisaks kokkuleppele ja õigusabikuludele pidi ettevõte parandama kohtu järelevalve all oleva ajakava järgi. Pärast ehitas see ligipääsetavuse tagasi oma disainisüsteemi ja CI-torustikku, lisas ekraanilugeja testimise valmisoleku definitsiooni ja koolitas oma meeskondi. Uuesti ehitatud ligipääsetav kassa parandas ka konversiooni ja vähendas tugikontakte kõigile: parandused, mis aitasid ekraanilugejakasutajaid (selged sildid, veateated, loogiline järjekord), aitasid kõiki kasutajaid.

**Riigisektor.** Avalik toetusamet oli õiguslikult kohustatud täitma oma veebitaotluse jaoks WCAG 2.1 AA-d. Varajane testimine pimedate ja halva nägemisega kasutajatega, ainult klaviatuuri kasutajatega ning kognitiivse puudega kasutajatega paljastas, et ainult värviga „kohustusliku välja“ näitaja, ligipääsmatu kuupäevavalija ja teatamata valideerimisvead takistasid inimesi lõpetamast. Nende parandamine semantilise märgistuse, nähtava fookuse, elava piirkonna veateadete ja [lihtkeelse](https://en.wikipedia.org/wiki/Plain_language) abiga lasi puudega kodanikel esimest korda iseseisvalt taotleda. See vähendas sõltuvust kohapealsest abist ja langetas teenindamise kulu, täites samal ajal õigusliku mandaadi.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Ärijuhtum toetub turu ulatusele, õiguslikule riskile, teenindamise kulule ja kvaliteedile. Puudega inimesed ja nende perekonnad kontrollivad märkimisväärset ostujõudu; nende välistamine loobub sellest. Ligipääsetavad teenused vähendavad vajadust kallite abistatud kanalite (telefoni- ja kohapealne abi) järele, mis on otsene operatiivkokkuhoid, eriti riigi jaoks. Ja kuna ligipääsetavuse parandused (selged sildid, klaviatuuritugi, loetav sisu, töökindel märgistus) aitavad kõiki, tõstavad need tavaliselt üldist lõpetamist ja rahulolu.

TCO osas on kasutuselevõtu kulu koolitus, tööriistad ja ligipääsetavuse ehitamine komponentidesse ja torustikesse, kõik tagasihoidlik, kui seda algusest peale teha. Mittekasutuselevõtu kulu on tõsine ja tuleb mitmest suunast: õiguslik vastutus (hagid, kokkulepped, kohtu määratud parandamine, regulatiivsed karistused), palju suurem kulu tähtaja surve all järelpaigaldamisel, mainekahju ja välistatud kasutajate teenindamise pidev kulu kallimate kanalite kaudu. Järelpaigaldus maksab tavaliselt mitu korda rohkem kui sissekavandamine oleks maksnud.

Juhtumi esitamiseks juhtkonnale alustage õigusliku kohustusega seal, kus see kehtib (see on vaieldamatu riigi jaoks ja üha enam erasektori jaoks). Seejärel kvantifitseerige adresseeritav populatsioon, mida välistate, selle välistuse abistatud kanali kulu ja „äärekivi-lõike“ võidud kõigile kasutajatele. Positsioneerige ligipääsetavust kui riskijuhtimist pluss kvaliteeti, mitte heategevust.

## Antimustrid ja lõksud

- **Ligipääsetavus väljalaskeeelse märkeruuduna**: audit lõpus pideva praktika asemel, garanteerides kalli viimase hetke ümbertöö.
- **„Div-supp“**: mittesemantiline märgistus klõpsukäsitlejatega üldistel elementidel, nähtamatu abitehnoloogiale.
- **ARIA väärkasutus**: ARIA külge kruvimine katkisele märgistusele, mis eksitab ekraanilugejaid rohkem kui lihtne märgistus.
- **Ainult värviga teave**: olek näidatud ainult värviga, nähtamatu värvipimedatele kasutajatele.
- **Nähtamatu fookus**: fookuskontuuride eemaldamine esteetika pärast, jättes klaviatuurikasutajad hätta.
- **Klaviatuurilõksud**: modaalaknad ja vidinad, mis lõksustavad või kaotavad fookuse.
- **Automaatskannimise rahulolu**: skanneri läbimine ja eeldus, et toode on ligipääsetav.
- **Ligipääsetavuse ülekatted**: kolmanda osapoole „ühe rea paranduse“ vidinad, mis ei anna tõelist vastavust ja võivad kogemust halvendada.
- **Puudega kasutajate välistamine uuringust**: kavandamine kujuteldavale puudega kasutajale päris kasutajatega testimise asemel.

## Küpsusmudel

**Tase 1: algatamine.** Ligipääsetavuse praktikat pole. Probleemid avastatakse ainult siis, kui kasutaja kaebab või saabub hagi, ja reageerimine on reaktiivne. Märgistus on mittesemantiline ja testimata ning keegi ei oma probleemi.

**Tase 2: arendamine.** Teadlikkus on olemas ja mõned meeskonnad tegutsevad selle põhjal: automaatne skanner ühes ehituses, klaviatuuriläbikäik teises, väljalaskeeelne audit enne suurt väljalaset. Praktika on lihtne ja meeskondade vahel ebajärjekindel, ligipääsetavus on endiselt hilise etapi kontrollnimekiri ja seda prioriteedist alandatakse sageli ajakava surve all.

**Tase 3: standardimine.** WCAG 2.2 AA on dokumenteeritud standard, mis on kogu organisatsioonis jõustatud. Ligipääsetavus on ehitatud disainisüsteemi, nii et komponendid tarnitakse vaikimisi ligipääsetavana, testitakse automaatselt ja käsitsi ning kirjutatakse valmisoleku definitsiooni. Meeskonnad on koolitatud, omanik või tippkeskus eksisteerib ja parandusprotsess on määratletud.

**Tase 4: juhtimine.** Ligipääsetavust mõõdetakse ja kontrollitakse andmetega lähtetasemete vastu. Organisatsioon jälgib vastavuse mõõdikuid aja jooksul (skanneri läbimismäärad, avatud barjääride arv tõsiduse järgi, ekraanilugeja testi katvus kriitilistel teekondadel ja parandamise aeg), aruandleb neist meeskonna kaupa armatuurlaual ja käsitleb regressioone ehitusvigadena, mitte nõuandvate hoiatustena. Sihid seatakse lähtetaseme vastu ja edusamme vaadatakse üle, nii et meeskond, kes libiseb, on nähtav enne, kui audit selle leiab.

**Tase 5: orkestreerimine.** Ligipääsetavust parandatakse pidevalt ja see on lõimitud üle organisatsiooni. Puudega inimesed on osa uuringust ja testimisest korduvalt ning ligipääsetavus on põimitud hangetesse, disainitokenitesse ja CI-sse. Organisatsioon kohandub, kui standardid liiguvad (võttes kasutusele uusi WCAG kriteeriume ja valmistudes WCAG 3.0-ks), ning mõjutab tarnijaid ja partnereid, et kogu tarneahel vastaks.

## Arutelumõtted

- Kuidas hoida ligipääsetavust prioriteedist alandamast, kui tähtajad pingestuvad?
- Milline on õige segu automaatsest, käsitsi ja kasutajatestimisest teie riskiprofiili jaoks?
- Kuidas peaks ligipääsetavuse vastavus olema kirjutatud tarnijalepingutesse ja hangetesse?
- Kuidas käsitleda lõhet WCAG vastavuse ja puudega inimeste tõelise kasutatavuse vahel?
- Kuidas peaksid meeskonnad valmistuma WCAG 3.0-ks, ehitades täna 2.2 järgi?
- Kuidas õiglaselt ja austavalt värvata ja hüvitada puudega osalejaid uuringus?

## Põhijäreldused

- Ligipääsetavus on kvaliteediatribuudi lähtetase ja riigi jaoks õiguslik nõue.
- Kavandage WCAG 2.2 AA järgi põrandana; kasutage POUR-printsiipe mentaalmudelina.
- Esmalt semantiline HTML; ARIA ainult tõeliste lünkade täitmiseks, õigesti tehtuna.
- Automaattööriistad tabavad umbes kolmandiku probleemidest; käsitsi ja abitehnoloogia testimine on hädavajalik.
- Testige puudega inimestega, mitte ainult nende jaoks.
- Ligipääsetavuse sissekavandamine on odav ja vastupidav; järelpaigaldus on kallis ja habras.
- Ligipääsetav disain on parem disain kõigile: äärekivi-lõike efekt on päris.

## Viited ja lisalugemine

- W3C, *Web Content Accessibility Guidelines (WCAG) 2.2* ja toetavad Understanding/Techniques dokumendid
- W3C, *WAI-ARIA Authoring Practices Guide*
- W3C Web Accessibility Initiative (WAI), sissejuhatavad ja õppematerjalid
- Laura Kalbag, *Accessibility for Everyone*
- Sarah Horton ja Whitney Quesenbery, *A Web for Everyone*
- Regine Gilbert, *Inclusive Design for a Digital World*
- U.S. Section 508 standardid ja Section508.gov juhised
- Euroopa standard EN 301 549 ja Euroopa ligipääsetavuse akt
- Valitsuse ligipääsetavuse juhised (nt UK GDS accessibility manual)
- WebAIM, uuringud ja artiklid, sealhulgas iga-aastased ligipääsetavuse analüüsid
