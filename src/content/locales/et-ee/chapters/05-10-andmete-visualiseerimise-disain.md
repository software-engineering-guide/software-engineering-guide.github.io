# 5.10 Andmete visualiseerimise disain

## Ülevaade ja motivatsioon

Diagramm on tindist tehtud argument. Kui joonistate andmed, valite, mida lugeja esimesena märkab, mida ta võrdleb ja millise järelduseni ta jõuab kahe sekundi jooksul, enne kui edasi liigub. Tehke seda hästi ja raske küsimus vastab iseenesest: trend on ilmne, kõrvalekalle hüppab silma, kaks rühma erinevad selgelt. Tehke seda halvasti ja samad andmed eksitavad, hämmastavad või lihtsalt tüütavad ning otsus, mida need pidid toetama, tehakse tunde põhjal. [Andmete visualiseerimine](https://en.wikipedia.org/wiki/Data_and_information_visualization) on disainikäsitöö, mis muudab numbrid piltideks, mis lasevad inimestel näha, mida numbrid tähendavad.

See peatükk käsitleb seda käsitööd: õige diagrammi valimist, andmete ausat kodeerimist, värvi ja paigutuse kasutamist nii, et silm maandub seal, kus peab, ning kogu asja ligipääsetavana hoidmist. See kuulub 5. ossa, sest diagramm on liides ja pärib kõik ülejäänud osa omast. See ehitab [kasutajakogemuse](https://en.wikipedia.org/wiki/User_experience) (UX) alustele peatükist 5.1, laenab tokenid ja komponendid peatüki 5.2 disainisüsteemidest, peab täitma peatüki 5.3 ligipääsetavuskohustused ning räägib peatüki 5.4 sisudisaini lihtsas sihipärases hääles. See jääb tahtlikult torustikust eemale. Analüütika ja ärianalüüsi andmetorustikud, laod ja aruandlustööriistad (peatükk 7.3) on teine teema, nagu ka peatüki 7.5 laiem otsusteadus ja andmekultuur. Siin õpite, kuidas pilti heaks teha, olenemata sellest, kust andmed pärinevad.

Suurte meeskondade jaoks on panused koordineerimine ja usaldus. Kui iga meeskond kujundab oma diagramme, saab ettevõttest viiskümmend dialekti „tulu aja jooksul“, igaühel erinevad teljed, värvid ja ümardamine, ning juhid õpivad kõiki mitte usaldama. Ettevõtte keskkondades suunab eksitav armatuurlaud päris eelarve valesse suunda. Riigis on avalik diagramm suhtlusakt kodanikega ja peatüki 10.16 huvirühmade kommunikatsiooni küsimus: kärbitud telg rahvatervise graafikul võib miljoneid paanikasse ajada või valesti rahustada ning ligipääsetavus on õiguslik kohustus, mitte eelistus. Hea visualiseerimisdisain on viis, kuidas andmed teenivad õiguse, et neid usutaks.

## Põhiprintsiibid

- Alustage küsimusest, mis lugejal on, siis valige diagramm, mis sellele vastab.
- Sobitage visuaalne kodeering andmetüübiga: asukoht täpseks võrdluseks, toon kategooriate jaoks.
- Maksimeerige andmeid kandva tindi osa; kustutage kaunistused, mis midagi ei kanna.
- Kasutage eeltähelepanu atribuute tahtlikult, et silm maanduks esmalt punktil.
- Valige paletid andmete rolli järgi (järjestikune, hajuv, kategooriline) ja hoidke need värvipimeduse suhtes ohutuna.
- Ärge iial toetuge ainult värvile; pakkuge teksti, struktuuri ja tabeli varuvarianti.
- Öelge skaala kohta tõtt: ei mingeid kärbitud telgi, eksitavaid pindalasid ega põhjendamatuid topelttelgi.
- Annoteerige sisenägemust; ärge laske lugejal seda otsida.

## Soovitused

### Alustage küsimusest, siis valige diagramm

Iga hea diagramm algab küsimusest, mitte andmekogumist. Enne kui haarate diagrammitüübi järele, nimetage lugeja küsimus ühes lauses, siis sobitage see ülesandega. Võrdlus („kumb on suurem?“) tahab [tulpdiagrammi](https://en.wikipedia.org/wiki/Bar_chart), kus pikkused asuvad ühisel baasjoonel ja silm järjestab need vaevata. Trend aja jooksul („kuhu see liigub?“) tahab [joondiagrammi](https://en.wikipedia.org/wiki/Line_chart), sest ühendatud joon loetakse pideva muutusena. Jaotus („kuidas see on hajutatud?“) tahab histogrammi või karpdiagrammi, mis näitavad kuju, keskpunkti ja kõrvalekaldeid. Osa tervikust („milline osa on iga tükk?“) on tavaliselt paremini teenindatud virnastatud tulpega kui sektordiagrammiga, sest inimesed võrdlevad pikkusi palju täpsemalt kui nurki; jätke [sektordiagramm](https://en.wikipedia.org/wiki/Pie_chart) kahe-kolme tüki jaoks, kus jaotus on kogu lugu. Seos („kas need kaks liiguvad koos?“) tahab [punktdiagrammi](https://en.wikipedia.org/wiki/Scatter_plot), ainus diagramm, mis paljastab korrelatsiooni ja klastrid ühe pilguga.

Distsipliin on lasta küsimusel diagramm valida, mitte vastupidi. Diagrammitüüp, mis on valitud, sest see näeb muljetavaldav välja (3D lõhutud sektordiagramm, radardiagramm, sõõrik numbriga augus), on otsus, mis on tehtud disaineri, mitte lugeja kasuks. Kui tabel vastaks küsimusele kiiremini (lugeja, kes vajab nelja rea täpseid arve, ei vaja diagrammi üldse), kasutage tabelit. Diagramm on õigustatud ainult siis, kui pilt paljastab mustri, mida numbrid ruudustikul peidaksid.

### Sobitage visuaalne kodeering andmetega

Diagramm töötab, kaardistades andmed visuaalsetele omadustele ja need omadused ei ole võrdsed. Aastakümnete taju-uuringud järjestavad need. Asukoht ühisel skaalal on kõige täpsem kanal, mis inimestel on, mistõttu tulbad ja punktid ühisel teljel võidavad võrdlusel kõik muu. Pikkus tuleb järgmisena, siis nurk ja kalle, siis pindala, siis värvi intensiivsus ja lõpuks toon, mis on koguse hindamiseks peaaegu kasutu, kuid suurepärane kategooriate sildistamiseks. Kulutage oma täpseim kanal oma kõige olulisemale kogusele.

Sobitage kanal ka andmetüübiga. Kvantitatiivsed andmed (arvud, summad, kestused) kuuluvad asukohale, pikkusele või järjestikusele värviskaalale. Ordinaalseid andmeid (väike, keskmine, suur) võib kodeerida järjestatud suuruse või heledast tumedani skaalaga. Kategoorilised andmed (piirkond, tootesari, partei) kuuluvad toonile või kujule, mitte iial suurusele, mis vihjab, et üks kategooria on „rohkem“ kui teine. Klassikaline viga on kategooria kodeerimine vikerkaarena, nii et lugeja silm leiutab järjekorra, mida andmetes pole. Kodeerige kogus seal, kus silm loeb kogust, ja identiteet seal, kus silm loeb identiteeti.

### Püüdke graafilise tipptaseme poole: maksimeerige andmetint

Edward Tufte andis visualiseerimisele selgeima disainieetika ja seda tasub sisse võtta. Tema keskne mõõt on [andmetindi suhe](https://en.wikipedia.org/wiki/Data-ink_ratio): kogu lehel oleva tindi (või pikslite) hulgast, milline osa tegelikult andmeid kodeerib? Kõik muu (rasked ruudustikujooned, raamitud äärised, varjud, taustatäited, üleliigsed legendid, dekoratiivne 3D) on maks lugeja tähelepanule. Tufte nimetab seda kaunistust diagrammiprügiks ja juhis on otsekohene: kustutage see. Heledamaks ruudustikujooned, kuni need sosistavad, jätke diagrammi äär ära, sildistage andmeid otse, selle asemel et sundida reisi legendi juurde, ja laske andmetel seista peaaegu üksi. Diagramm on valmis mitte siis, kui pole midagi lisada, vaid siis, kui pole midagi, mida eemaldada ilma tähendust kaotamata.

Üks Tufte idee väärib meeskondade jaoks erilist mainimist: väikesed kordused. Selle asemel et toppida kaheksa seeriat ühte sassi joondiagrammi, joonistage kaheksa väikest diagrammi ruudustikku, igaühel samad teljed ja skaala, üks seeria kohta. Silm skaneerib ruudustikku ja märkab erandit koheselt, sest iga paneel on otse võrreldav. Väikesed kordused muudavad „liiga palju jooni lugemiseks“ „leheks, mida saab sirvida“ ja need skaleeruvad palju paremini kui rohkem värvi ja rohkem legendikirjeid ühele ülekoormatud graafikule kuhjamine.

### Kasutage eeltähelepanu atribuute ja visuaalset hierarhiat

Mõned visuaalsed erinevused registreeruvad enne teadlikku tähelepanu, sekundi murdosaga, ilma et lugeja neid „otsiks“. Need eeltähelepanu atribuudid (üksik punane punkt hallide seas, üks pikem tulp, üks üksus ruumis eraldatud) on kõige võimsam tööriist, mis teil on silma suunamiseks. Kasutage neid tahtlikult. Kui diagrammi mõte on, et üks piirkond jääb maha, värvige see piirkond ja tehke ülejäänud hallid; lugeja näeb sõnumit enne pealkirja lugemist. Kui kõik on hele ja julge, ei ole miski, sest kontrast on suhteline ja rõhutuste leht on müra leht.

See on visuaalne hierarhia rakendatuna andmetele: otsustage üks asi, mida lugeja peaks esmalt märkama, ja kulutage oma tugevaim signaal sinna. Pealkiri ja annotatsioon ütlevad järelduse sõnadega. Värv ja kaal osutavad tõendile. Kõik toetav (teljed, ruudustikujooned, sekundaarsed seeriad) taandub hallile, et esiplaan saaks rääkida. Diagramm ilma hierarhiata palub lugejal teha disaineri tööd välja mõelda, mis loeb.

### Valige värv rolli järgi ja tehke see värvipimedusele ohutuks

Värv on kanal, mida kõige sagedamini väärkasutatakse, seega käsitlege seda süsteemina kolme perekonnaga. Järjestikune palett jookseb heledast tumedani ühes tooniga ja kodeerib kogust, mis läheb madalast kõrgeni (rahvastikutihedus, tulu). Hajuv palett on kaks tooni, mis kohtuvad neutraalses keskpunktis, ja kodeerib kõrvalekallet keskpunktist (temperatuurianomaalia, kasum ja kahjum nulli ümber, küsitluse nõustumine neutraalse ümber). Kategooriline palett on komplekt eristuvaid toone gruppide sildistamiseks ilma järjekorrata; hoidke see umbes seitsme värvi juures, sest sealt kaugemal lugeja neid enam ei erista. Vale perekonna valimine (kategooriline vikerkaar koguse jaoks, järjestikune skaala järjestamata kategooriate jaoks) võitleb lugeja tajuga.

Seejärel tehke see ligipääsetavaks, sest umbes üks mees kaheteistkümnest on mingil kujul [värvipime](https://en.wikipedia.org/wiki/Color_blindness). Punane ja roheline on klassikaline lõks: punane-halb, roheline-hea diagramm on nähtamatu kõige tavalisema puude puhul. Valige värvipimedusele ohutud paletid (sinine-oranž hajuvad skeemid ja hästi testitud kategoorilised komplektid sellistest tööriistadest nagu ColorBrewer on ohutud alguspunktid) ja verifitseerige, simuleerides levinumaid puudeid enne tarnimist. Kontrollige ka kontrasti, et tekst ja märgid vastaksid peatüki 5.3 ligipääsetavusstandardites nõutud suhetele. Värv peaks tugevdama sõnumit, mis elab ilma temagi üle.

### Ärge toetuge ainult värvile; pakkuge alternatiive

Ligipääsetavus andmete visualiseerimises ulatub palettivalikust kaugemale. Põhireegel [Web Content Accessibility Guidelines](https://en.wikipedia.org/wiki/Web_Content_Accessibility_Guidelines)'ist (WCAG) on, et värv ei tohi iial olla ainus viis teabe edastamiseks. Seega siduge värv teise vihjega: otsesed sildid, eristuvad kujud või markerid punktdiagrammil, erinevad joonestiilid (pidev, katkendlik) joondiagrammil või tekstisilt olulisel tulbal. Lugeja, kes ei erista teie toone, peaks ikkagi saama täieliku sõnumi liigsest kodeeringust.

Pakkuge tõelist tekstialternatiivi ja varuvarianti. Diagrammipilt vajab alt-teksti, mis ütleb järelduse, mitte „müügi diagramm“, ning pikemat kirjeldust või allkirja, mis nimetab trendi. Kus iganes praktiline, pakkuge aluseks olevaid andmeid ligipääsetava tabelina, et ekraanilugeja kasutaja ja arvutustabelimeelne analüütik saaksid mõlemad numbrid otse kätte. See peegeldab peatüki 5.2 distsipliini „lahendage see üks kord komponendis“: ehitage ligipääsetavad diagrammikomponendid õigete rollide, interaktiivsete elementide klaviatuurifookuse ja sisseehitatud tabelivaatega, et iga meeskond pärib ligipääsetavuse, mitte ei leiuta seda uuesti armatuurlaua kohta.

### Teadke, kas uurite, selgitate või jälgite

Diagrammid teenivad kolme erinevat tööd ja nende segiajamine toodab halba tööd. Uuriv visualiseerimine on teie, analüütiku jaoks, kes otsib andmetest huvitavat; see võib olla kiire, tihe ja inetu, sest publik on üks ekspert, kes itereerib. Selgitav visualiseerimine on publiku jaoks, edastades konkreetset leidu, mida te juba mõistate; see on tahtlik, annoteeritud ja lõigatud ühe sõnumini ning kuulub peatüki 10.16 jutustamisse. Armatuurlaud on kolmas asi: püsiv, ühe pilguga loetav kuva teadaolevate mõõdikute jälgimiseks aja jooksul, optimeeritud küsimusele „kas midagi on praegu valesti?“, mitte ühekordsele argumendile.

Sobitage kavand tööga. Selgitav diagramm pealkirja ja ühe esiletõstetud seeriaga on vale jälgimisarmatuurlaua jaoks, kus lugeja vajab ühe pilguga paljusid mõõdikuid ja järjepidevat paigutust, et silm õpiks paigutuse ära. Jutustava annotatsiooniga täidetud armatuurlaud on iga hommikune kontrollimine kurnav. Ja toorete graafikutega täidetud uuriv märkmik ei tohiks iial anda juhile üle justkui see oleks selgitus. Otsustage esmalt töö; kavand järgneb.

### Ärge eksitage: ausad skaalad, ausad pindalad

Kiireim viis usaldust hävitada on diagramm, mis valetab, nähes samal ajal tõene välja. Kõige tavalisem vale on kärbitud telg: tulpdiagrammi y-telje alustamine 90-st, mitte 0-st, muudab 2% erinevuse kaljuks, sest tulba pikkus ei vasta enam väärtusele. Tulbad peavad algama nullist, alati; joondiagrammid, mis kodeerivad muutust, mitte suurust, võivad kasutada nullist erinevat baasjoont, kui sildistate selle selgelt. Teine lõks on topelttelg: kaks y-skaalat ühel diagrammil lasevad teil luua mis tahes korrelatsiooni, mida soovite, skaalasid libistades, ja lugejad märkavad harva. Eelistage kahte joondatud diagrammi või indekseeritud vaadet. Kolmas on eksitav pindala: kui skaleerite ikooni või mulli nii laiuse kui kõrguse järgi väärtuse esindamiseks, kasvab pindala ruuduna ja liialdab erinevust metsikult; skaleerige pindala, mitte küljepikkuse järgi.

Käsitlege neid ausa mängu reeglitena, mitte stiilieelistustena. Diagramm on väide, millele te palute lugejal usaldada, ja iga selline moonutus kasutab ära taju toimimist, et panna väike asi tunduma suur või seosetu asi tunduma seotud. Allolevad riigi- ja ettevõtte näited näitavad, kui kallis see reetmine muutub, kui publik on avalikkus või juhatus.

### Annoteerige sisenägemust ja lisage interaktiivsust vaoshoituse ga

Diagramm, mis paneb lugeja punkti leidma, on poolik. Annoteerige see: pealkiri, mis ütleb leiu („Registreerumised kahekordistusid märtsi käivituse järel“), mitte teema („Registreerumised aja jooksul“), märge võtmesündmusel, viitejoon sihile või keskmisele. Annotatsioon on koht, kus peatüki 5.4 disain kohtub pildiga; sõnad kannavad argumenti ja märgid annavad tõestuse.

Interaktiivsus teenib oma koha ainult siis, kui see vastab päris järelküsimusele. Vihjed täpsete väärtuste jaoks, filtreerimine segmendile ja süvitsiminek detaili aitavad kõik, kui lugejal on järgmine küsimus, mida staatiline diagramm ei mahuta. Kuid interaktiivsus on kulu: see peidab teabe hõljutamise taha, ebaõnnestub puutel ja klaviatuurikasutajatel ning võib jõudluse roomama tõmmata. Veebis jälgige peatüki 5.6 renderdamiseelarvet: kümned tuhanded punktid tahavad lõuendit või koondvaadet, mitte kümneid tuhandeid üksikuid dokumendielemente. Tehke vaikimisi staatiline vaade nii, et see jutustab kogu põhilugu, ja laske interaktsioonil sügavust selle all paljastada.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| Ehitage visualiseering oma tootes | Täielik kontroll kavandi, ligipääsetavuse, interaktsiooni üle | Maksab inseneeriaaega; te omate jõudlust ja hooldust |
| Kasutage BI-tööriista diagramme | Kiire, odav, ühendatud ladu | Üldine välimus; piiratud ligipääsetavuse ja annotatsiooni kontroll |
| Interaktiivsed diagrammid | Vastab järelküsimustele; uurige kohapeal | Aeglasem, raskem ligipääsetavaks teha, ebaõnnestub printimisel ja puutel |
| Staatilised diagrammid | Kiired, ligipääsetavad, printimisvalmis, üheselt mõistetavad | Ei vasta lugeja järgmisele küsimusele |
| Armatuurlaud | Paljude teadaolevate mõõdikute ühe pilguga jälgimine | Kehv ühekordseks argumendiks; kiusab mõõdikute laialivalgumisega |
| Selgitav diagramm | Edastab ühe sõnumi jõuga | Vale jälgimiseks või avatud uurimiseks |
| Rikkalik värv ja efektid | Silmatorkav; tundub viimistletud | Diagrammiprügi; kahjustab andmetindi suhet ja ligipääsetavust |

Korduv pinge on väljendusrikkus versus ausus ja selgus. Iga funktsioon, mis teeb diagrammi rikkamaks (teine telg, värvigradient, 3D perspektiiv, animatsioon), lisab ka viisi eksitada või punkt matta. Lahendage see vaikimisi vähemaga: lihtsaim diagramm, mis küsimusele vastab, vähimas värvides, skaalaga, mis ütleb tõtt. Lisage väljendusrikkust ainult siis, kui konkreetne lugeja küsimus seda nõuab, ja makske ligipääsetavuse ja jõudluse hind teadlikult. Teine püsiv kompromiss on ehitada versus osta. BI-tööriist toob diagrammi ekraanile minutitega ja on õige valik sisemiseks jälgimiseks; kliendile suunatud tootesse manustatud visualiseering vajab tavaliselt kavandi, ligipääsetavuse ja jõudluse kontrolli, mida annab ainult sihipäraselt ehitatud komponent.

## Küsimused meeskonnaga arutamiseks

1. **Kas meie diagrammidel on üks visuaalne keel või leiutab iga meeskond oma?** Kui iga meeskond valib oma värvid, telgede konventsioonid, ümardamise ja diagrammitüübid, kogub organisatsioon dialekte, mis vaikselt õõnestavad usaldust: kaks armatuurlauda, mis näitavad „aktiivseid kasutajaid“ erinevate skaalade ja erinevate rohelistega, õpetavad juhtidele, et andmetele ei saa loota. Tooge kolm sama mõõdiku diagrammi kolmelt meeskonnalt ja asetage need kõrvuti. Lüngad, mida leiate (kärbitud telg siin, kategooriate vikerkaar seal, tulu tuhandetes ühel ja miljonites teisel), on argument jagatud diagrammikomponentide raamatukogu jaoks, millel on kokkulepitud paletid, vaikimisi telgede reeglid ja sisseehitatud ligipääsetavus, valitsetuna nagu peatüki 5.2 disainisüsteem. Eesmärk on, et iga ettevõtte diagramm loeb õigesti esimesest pilgust, sest grammatika on jagatud.

2. **Kas meie kõige olulisemad diagrammid elaksid üle värvipimeda lugeja ja ekraanilugeja?** Ligipääsetavust andmete visualiseerimises on lihtne vahele jätta, sest diagrammid näevad ikka hästi välja inimestele, kes need ehitasid, ja see ongi lõks. Võtke kolm diagrammi, mida teie juhtkond kõige sagedamini näeb, ja laske need läbi värvipimeduse simulaatori, seejärel proovige neist aru saada ekraan väljas, kasutades ainult alt-teksti ja mis tahes tabeli varuvarianti. Kui punane-roheline staatusdiagramm muutub lamedaks, kui alt-tekst ütleb „diagramm“ ja mitte midagi enamat või kui aluseks olevate numbriteni ei pääse ilma hiireta, olete leidnud lugejate rühma, keda te praegu välistate, mis avaliku sektori töös on õiguslik kokkupuude peatüki 5.3 standardite all. Otsustage, kes omab selle parandamist ja kas parandus kuulub jagatud komponenti, et see lahendataks üks kord.

3. **Kas iga otsust juhtiva diagrammi puhul saame osutada küsimusele, millele see vastab, ja kinnitada, et see ei eksita?** Paljud diagrammid on olemas, sest keegi tegi need kunagi, mitte sellepärast, et need vastaksid elavale küsimusele, ning mõned enim vaadatud moonutavad skaalat, ilma et keegi märkaks. Käige läbi oma peamiste armatuurlaudade diagrammid ja nimetage igaühe kohta otsus, mida see teavitab, ning kontrollige selle terviklikkust: tulbad nullist, ei mingit põhjendamatut topelttelge, pindalad skaleeritud ausalt, pealkiri, mis ütleb leiu, mitte teema. Diagrammid, mis ei vasta ühelegi praegusele küsimusele, on kustutamise kandidaadid ja eksitavad on kiireloomulise parandamise kandidaadid, sest diagramm, mis vaikselt liialdab erinevust, on hullem kui üldse mitte diagrammi. See seostub otse peatüki 7.5 otsusekultuuriga: meeskond, kes usaldab oma diagramme, teeb kiiremaid paremini põhjendatud otsuseid.

4. **Kui meeskond vajab diagrammi, kas haarame esmalt BI-tööriista sisseehitatud diagrammide või valitsetud komponentide raamatukogu järele ja kes otsustab, kumb?** Tõmme BI-tööriista poole on päris: see on kiire, odav ja juba ladu külge ühendatud, seega enamik jälgimisarmatuurlaudu kuulub sinna. Kuid selle üldised vaikeseaded on kohad, kuhu hiilivad dialektid ja diagrammiprügi, ning selle ligipääsetavuse ja annotatsiooni kontrollid on tavaliselt nõrgad, mis loeb kõige rohkem kliendile suunatud ja avalike diagrammide jaoks, mis kannavad teie mainet. Suure organisatsiooni jaoks on oht, et vaikeväärtus pole iial otsustatud, nii et iga meeskond triivib sellele, mis on kõige lihtsam, ja kogu maastik killustub. Tooge inventuur sellest, kus diagramme täna tegelikult ehitatakse, mõned kõrvuti näited BI-tööriistast versus sihipäraselt ehitatud komponendist ja ligipääsetavuse lüngad mõlemas. Ettevõtte ja riigi keskkondades arvestage hankeolukorraga: olete sageli aastateks lukustatud ühele BI-platvormile, nii et teadke täpselt, milliseid diagramme see suudab ausalt ja ligipääsetavalt renderdada ja millised vajavad valitsetud komponenti, enne lepingut, mitte pärast.

5. **Kellel on lubatud avaldada diagramm välisele või juhtkonna publikule ja millise ülevaatuse see enne läbib?** Iseteeninduslik analüütika on tõeline hüve, kuid see tähendab, et eksitav diagramm võib jõuda juhatuse või avalikkuse ette ilma teise silmapaarita ning kärbitud telge või sildistamata tippu avalikul graafikul on palju raskem tagasi võtta kui ennetada. Pinge on kiiruse ja autonoomia vs terviklikkuse ja usalduse vahel: värav liiga kõvasti ja inimesed lähevad teist teed, värav liiga vähe ja te tarnite diagrammi, mis ajab paanikasse turu või valijaskonna. Tooge oma kõige nähtavamate diagrammide praegune avaldamisrada, näited, mis jõudsid välise publikuni ilma ülevaatuseta, ja tõend selle kohta, kas meetod ja ebakindlus on diagrammil endal annoteeritud. Avaliku sektori ja reguleeritud töös on see terav: ametlik statistika on suhtlus kodanikega ja peatüki 10.16 huvirühmade usalduse küsimus, seega nimetage, kes kinnitab, millist terviklikkuse ja ligipääsetavuse kontrollnimekirja nad rakendavad ja kus vastutus asub, kui diagramm eksitab.

6. **Kuhu oleme lisanud interaktiivsust ja kas vaikimisi staatiline vaade jutustab ikka kogu loo ilma hiireta?** Interaktiivsus on köitev ja kallis: see peidab väärtused hõljutamise taha, läheb katki puutel ja klaviatuurikasutajatel ning võib renderdamiseelarve suurtel andmekogumitel roomama tõmmata, nagu peatükk 5.6 hoiatab. Konkureeriv kaalutlus on, et päris järelküsimus (täpne väärtus, süvitsiminek, filtreeritud segment) on mõnikord kulu väärt, seega on eesmärk vaoshoitus, mitte keeld. Tooge nimekiri interaktiivsetest diagrammidest, mida tarnite, tulemused iga ühe proovimisest hiir eemal ja telefonis ning jõudlusnumbrid, kui andmed kasvavad kümnete tuhandete punktideni. Ettevõtte ja riigi publiku jaoks on ligipääsetavuse nurk õiguslik kohustus peatüki 5.3 standardite all ning diagramme loetakse kioskites, väljatrükkidel ja abitehnoloogias, seega peab staatiline annoteeritud vaikeväärtus kandma põhisõnumit ja interaktsioon saab lisada ainult sügavust selle alla.

## Sektori vaade

**Idufirma.** Kiirus võidab, seega toetuge oma BI-tööriistas juba olevatele diagrammidele või kergele diagrammiraamatukogule, mitte ehitage visualiseerimiskomponentide maastikku, mida te mehitada ei suuda. Üks odav otsus, mis hiljem end tasub, on valida üks värvipimedusele ohutu palett ja tulbad-nullist harjumus esimesel päeval, et te ei kogu tosinat sama mõõdiku dialekti enne, kui teil on kümme klienti. Eelistage staatilist annoteeritud diagrammi, mis ütleb oma leiu, interaktiivse asemel, mida teil ei ole aega ligipääsetavaks teha.

**Väikeettevõte.** Ilma andmespetsialisti ja kitsa eelarvega käsitlege visualiseerimist asjana, mille saate tööriistadest, mille eest te juba maksate: arvutustabel, analüütika-SaaS, armatuurlaud teie CRM-is. Õppige käputäis terviklikkuse reegleid, mis loevad (tulbad algavad nullist, ei mingit vikerkaart koguse jaoks, ei mingit sektordiagrammi üheksa tükiga), ja rakendage valmis värvipimedusele ohutut paletti, mitte ei telli kohandatut. Ostke diagramm, ärge ehitage seda, ja hoidke oma tähelepanu selle õigesti lugemiseks.

**Suurettevõte.** Probleem on järjepidevus üle paljude meeskondade, seega valitsege visualiseerimist nagu disainisüsteemi: jagatud diagrammikomponentide raamatukogu kokkulepitud järjestikuste, hajuvate ja kategooriliste palettidega, ausate telgede vaikeseadetega, standardse numbrivormindusega ja sisseehitatud ligipääsetavusega. Jõustage seda visuaalse regressiooni ja terviklikkuse kontrollidega peatüki 8.1 tarnetorustikus, nii et diagramm, mis kärbib telge või ebaõnnestub kontrastis, blokeeritakse enne tarnimist. Tulu on, et diagramm mis tahes meeskonnalt loeb õigesti esimesest pilgust ja juhtkond lõpetab küsimise, millist numbri versiooni uskuda.

**Riigisektor.** Iga avalik diagramm on suhtlusakt ja avaliku vastutuse all, seega on ausad skaalad ja WCAG ligipääsetavus kohustused, mitte eelistused. Kohustage tulbad nullist, pindala kodeeritud pindalaga, värvipimedusele ohutud paletid, lihtkeelsed pealkirjad, mis ütlevad leiu, ja allalaaditav ligipääsetav tabel iga diagrammi kõrval. Annoteerige meetod ja ebakindlus diagrammil endal, et vaidlusalust arvu ei saaks taandada eksitavaks pealkirjaks, ja veenduge, et mis tahes hangitud BI-tööriist suudab neid standardeid täita, sest kohustus on teie olenemata tarnijast.

## Näited

**Idufirma.** Kümne inimesega analüütikaidufirma tarnib kliendile suunatud kasutusarmatuurlaua. Esimene versioon kasutab BI-tööriista vaiketeemat: kategooriavärvide vikerkaar, ruudustikujooned kõikjal ja sektordiagramm üheksa tükiga, mida keegi lugeda ei oska. Kasutajad kurdavad, et numbrid tunduvad ebausaldusväärsed. Meeskond ehitab selle ümber manustatud komponentidena väikese värvipimedusele ohutu paletiga, asendab sektordiagrammi sorteeritud tulpdiagrammiga, heledamaks ruudustikujooned ja lisab otsesed sildid, nii et legend kaob. Nad seavad pealkirjad, mis ütlevad leiud, ja lisavad igale diagrammile alt-teksti ja tabelilüliti. Armatuurlaua kasutus tõuseb, sest kliendid saavad seda lõpuks ühe pilguga lugeda, ja puhtam kavand muutub demodes müügiargumendiks.

**Suurettevõte.** Rahvusvahelisel pangal on sadu sisemisi armatuurlaudu, mille on ehitanud kümned meeskonnad, igaühel oma värvid ja telgede harjumused, ning juhid ei usalda neid rutiinselt, sest sama mõõdik näeb igas slaididekis erinev välja. Ettevõte toob oma BI-platvormi peale sisse valitsetud diagrammiraamatukogu: kokkulepitud järjestikused, hajuvad ja kategoorilised paletid; kindel reegel, et tulbatelgede algus on null; standardne numbrivormindus; ja ligipääsetavus sisse ehitatud igasse komponenti. Peatüki 8.1 tarnetorustiku visuaalse regressiooni kontroll blokeerib standardeid rikkuvad diagrammid. Aastaga loeb diagramm mis tahes meeskonnalt õigesti esimesest pilgust ja juhtkond lõpetab küsimise „millist selle numbri versiooni peaksin uskuma?“.

**Riigisektor.** Riiklik statistikaamet avaldab avalikke andmeid majanduse, tervise ja rahvastiku kohta ning selle diagramme loevad ajakirjanikud, poliitikakujundajad ja kodanikud, kes ei saa aluseks olevaid arve kontrollida. Amet käsitleb iga diagrammi suhtlusena avalikkusega ja peatüki 10.16 huvirühmade usalduse küsimusena. See kohustab ausaid skaalasid (tulbad nullist, ei mingeid eksitavaid topelttelgi, pindala kodeeritud pindalaga), värvipimedusele ohutuid hajuvaid palette piirkondlike võrdluste jaoks, lihtkeelseid pealkirju, mis ütlevad leiu, ja allalaaditavat ligipääsetavat tabelit iga diagrammi kõrval WCAG täitmiseks. Kui avaldatakse vaidlusalune arv, selgitab annotatsioon meetodit ja ebakindlust diagrammil endal, nii et kärbitud telg või sildistamata tipp ei saa iial muutuda eksitavaks pealkirjaks, mis õõnestab avalikku usaldust.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Hea visualiseerimisdisaini tulu on kiiremad paremad otsused ja vähem kalleid vigu. Armatuurlaud, mis paljastab probleemi ühe pilguga, lühendab aega signaalist tegevuseni ning diagramm, mis ütleb tõtt, hoiab ära eelarve jälitamise illusiooni, mille kärbitud telg tootis. Neid kasusid on raske arvele panna, kuid need on päris: iga juhtkonna koosolek, mis kulus vaidlusele, millist diagrammi uskuda, iga strateegia, mis on ehitatud valesti loetud trendile, ja iga klient, kes lahkub, sest teie toote analüütika oli ebalugetav, on kulu, mille selge kavand eemaldab. Kus diagrammid juhivad päris raha, nagu panga näites, ületab usaldatud numbrite väärtus nende hästi ehitamise kulu kaugelt.

Kasutuselevõtu kulu on enamasti ühekordne ja jagatud. Määratlete kokkulepitud paletid, telgede ja vormingu reeglid ning ligipääsetavuse vaikeseaded, siis kodeerite need diagrammikomponentide raamatukokku, et meeskonnad pärivad need, mitte ei otsusta uuesti armatuurlaua kaupa. Pideva omamise kulu on päris, kuid tagasihoidlik: raamatukogu hooldamine, selle ligipääsetavana hoidmine standardite arenedes ja ühekordsete kohandatud diagrammide laialivalgumise vastu seismine. Hooletuse kulu kasvab vaikselt: ebajärjekindlad, eksitavad, ligipääsmatud diagrammid õõnestavad usaldust kõigi teie andmete vastu, kutsuvad esile õigusriski reguleeritud ja avaliku sektori keskkondades ning tõukavad inimesi tagasi toorete arvutustabelite juurde, mis raiskab kogu investeeringu peatüki 7.3 analüütikaveergu. Juhtumi esitamiseks juhtkonnale siduge visualiseerimise kvaliteet tulemustega, mida nad juba jälgivad: otsustuskiirus, usaldus aruandluse vastu ja avalikus sektoris ligipääsetavuse vastavus.

## Antimustrid ja lõksud

- **Kärbitud tulbatelg:** tulpade alustamine nullist kõrgemalt, nii et väike erinevus tundub kuristikuna; kõige tavalisem diagrammivale.
- **Põhjendamatu topelttelg:** kaks y-skaalat ühel diagrammil, libisedes tootma mis tahes korrelatsiooni, mida autor näidata soovib.
- **Eksitav pindala:** ikooni või mulli skaleerimine küljepikkuse järgi, nii et selle pindala ja tajutud väärtus kasvab ruuduna.
- **Vikerkaar koguse jaoks:** järjestatud koguse kodeerimine järjestamata kategooriliste toonidega, nii et silm ei saa suurust lugeda.
- **Sektordiagramm paljude tükkidega:** rohkem kui kolm tükki, sundides lugejaid võrdlema nurki, mida nad hinnata ei saa; kasutage sorteeritud tulpa.
- **Diagrammiprügi:** rasked ruudustikujooned, äärised, 3D ja varjud, mis langetavad andmetindi suhet ja matavad signaali.
- **Värv ainsa vihjena:** punane-roheline staatus ilma sildi või kujuta, nähtamatu värvipimedatele lugejatele ja ekraanilugejatele.
- **Legendi jahtimine:** kauge legendi juurde reisi nõudmine seal, kus otsene silt joonel või tulbal teeks töö ära.
- **Kõik rõhutatud:** iga seeria julge ja hele, nii et kontrast variseb kokku ja miski ei paista silma.
- **Diagramm seal, kus tabel võidab:** pilt nelja täpse arvu jaoks, mida lugeja peab täpselt lugema.

## Küpsusmudel

- **Tase 1, algatamine:** Diagramme tehakse ad hoc mis tahes käepärases tööriistas. Värvid, teljed ja vormingud varieeruvad autori järgi, kärbitud teljed ja kategooriate vikerkaared on tavalised, ligipääsetavusele ei mõelda ja lugejad ei usalda tulemusi.
- **Tase 2, arendamine:** Mõned meeskonnad võtavad kasutusele põhipraktikad, kuid need on organisatsioonis ebajärjekindlad. Tulbad algavad kohati nullist, ilmne diagrammiprügi on ülevaatuses heaks kiitmata ja majapalett eksisteerib mõnel meeskonnal, kuid teine meeskond koridori lõpus tarnib ikka üheksa tükiga sektordiagrammi ja punane-roheline staatusdiagrammi.
- **Tase 3, standardimine:** Jagatud diagrammikomponentide raamatukogu kodeerib kokkulepitud järjestikused, hajuvad ja kategoorilised paletid, ausad telgede reeglid, standardse vorminduse ja ligipääsetavuse (värvipimedusele ohutu, alt-tekst, tabeli varuvariant). Standardid on dokumenteeritud ja jõustatud organisatsiooni ulatuses ning selgitavad, uuriva ja armatuurlaua kasutused on kavandi poolest eristatud.
- **Tase 4, juhtimine:** Visualiseerimise kvaliteeti mõõdetakse ja kontrollitakse lähtetasemete vastu. Ligipääsetavuse ja diagrammi terviklikkuse kontrollid jooksevad tarnetorustikus ja raporteerivad läbimise määrasid; diagrammide osa tulpadega nullist, kontrastivastava värvi ja tabeli varuvariandiga on jälgitav mõõdik; arusaadavust testitakse päris lugejatega lähtetaseme vastu; ja iga võtmemõõdiku lahknevate dialektide arvu jälgitakse, kuidas see ühe poole läheb. Standardeid rikkuvad diagrammid tabatakse enne väljalaset ning numbrid, mitte arvamus, juhivad, kus raamatukogu vajab tööd.
- **Tase 5, orkestreerimine:** Visualiseerimist täiustatakse pidevalt ja see on lõimitud üle organisatsiooni. Standardid kohanduvad, kui ligipääsetavusnõuded ja lugejate vajadused muutuvad, paletid, komponendid ja konventsioonid täpsustatakse mõõdetud tõendite põhjal, annotatsioon ja narratiiv on norm ning praktika on põimitud analüütika- ja otsusekultuuri, nii et diagramm mis tahes meeskonnalt loeb õigesti esimesest pilgust ja visuaalne keel areneb, kui organisatsioon õpib.

## Arutelumõtted

1. Milline diagramm teie peamisel armatuurlaual näeks teistsugune välja, kui selle telg algaks nullist, ja kas see muudab lugu?
2. Võtke oma kõige olulisem diagramm: kas selle sõnum elab üle halltoonides ja kui ei, milline liigne vihje seda parandaks?
3. Kus kasutate interaktiivset diagrammi, kui staatiline annoteeritud diagramm räägiks kogu loo kiiremini?
4. Kas teie diagrammide pealkirjad ütlevad leiud või teemad ja kes märkaks, kui pealkirjanumber vaikselt ümber pöörduks?
5. Milline teie diagrammidest ei vasta ühelegi praegusele otsusele ja mis oleks vaja selle kustutamiseks nii, et keegi seda ei igatseks?
6. Millal peaks meeskond ehitama visualiseeringu tootesse versus kasutama BI-tööriista ja kas teil on selle valimiseks kirjalik reegel?

## Põhijäreldused

- Alustage lugeja küsimusest, siis valige diagramm: tulbad võrdluseks, jooned trendiks, punktdiagramm seose jaoks, histogramm jaotuse jaoks, sorteeritud tulbad sektordiagrammide asemel osa-tervikust.
- Sobitage kodeering andmetega: kulutage asukoht ja pikkus oma kõige olulisemale kogusele ning kasutage tooni kategooriate, mitte suuruse jaoks.
- Püüdke graafilise tipptaseme poole: maksimeerige andmetindi suhet, kustutage diagrammiprügi, kasutage väikesi kordusi ning suunake silma eeltähelepanu kontrasti ja selge hierarhiaga.
- Käsitlege värvi süsteemina (järjestikune, hajuv, kategooriline), hoidke see värvipimedusele ohutuna ning ärge iial toetuge ainult värvile; pakkuge silte, alt-teksti ja tabeli varuvarianti.
- Öelge skaala kohta tõtt (tulbad nullist, ausad pindalad, ei mingeid põhjendamatuid topelttelgi), annoteerige sisenägemust ja lisage interaktiivsust ainult siis, kui päris järelküsimus seda nõuab.

## Viited ja lisalugemine

- Edward R. Tufte, *The Visual Display of Quantitative Information*
- Edward R. Tufte, *Envisioning Information*
- Stephen Few, *Show Me the Numbers: Designing Tables and Graphs to Enlighten*
- Stephen Few, *Information Dashboard Design: Displaying Data for At-a-Glance Monitoring*
- Cole Nussbaumer Knaflic, *Storytelling with Data: A Data Visualisation Guide for Business Professionals*
- Alberto Cairo, *The Truthful Art: Data, Charts, and Maps for Communication*
- Alberto Cairo, *How Charts Lie: Getting Smarter about Visual Information*
- William S. Cleveland, *The Elements of Graphing Data*
- Jacques Bertin, *Semiology of Graphics: Diagrams, Networks, Maps*
- Tamara Munzner, *Visualisation Analysis and Design*
- Cynthia A. Brewer, ColorBrewer: Colour Advice for Cartography (colorbrewer2.org)
- World Wide Web Consortium (W3C), *Web Content Accessibility Guidelines (WCAG) 2.2*
