# 2.5 Koodiülevaatus ja koostöö

## Ülevaade ja motivatsioon

[Koodiülevaatus](https://en.wikipedia.org/wiki/Code_review) on tava, kus keegi teine peale autori uurib muudatust enne selle ühendamist. See on üks suurima hoovaga kvaliteedi ja teadmiste jagamise tegevusi, mis tarkvaraorganisatsioonil on, ning suurte meeskondade jaoks ka peamine koordineerimise ja kultuuri mehhanism. Ülevaatus tabab defekte, levitab teadmisi koodibaasi kohta, jõustab standardeid ja mentoreerib insenere, kuid ainult siis, kui seda tehakse hästi. Halvasti tehtuna saab sellest pudelikael, hõõrdumise allikas või tempel, mis annab valekindluse.

Suurte meeskondade jaoks on ülevaatus koht, kus individuaalne töö kohtub kollektiivse omandiga. Sageli on see peamine kokkupuutepunkt inseneride vahel, kes muidu töötavad omaette, nii et selle normid kujundavad, kuidas kogu organisatsioon koostööd teeb. Ülevaatus levitab teadmisi, nii et ühtki süsteemi osa ei mõista ainult üks inimene, mis vähendab [bussiteguri](https://en.wikipedia.org/wiki/Bus_factor) riski, ohtu, mis tekib, kui teadmised on liiga vähestel inimestel ja mis vaevab suuri pikaealisi süsteeme. See loob ka auditiraja, kes mida muutis ja kes selle heaks kiitis.

Suurettevõtete ja riigiasutuste kontekstis on ülevaatusel sageli vastavusmõõde. [Vastutuste lahusus](https://en.wikipedia.org/wiki/Separation_of_duties) (ükski inimene ei kontrolli üksinda tervet tundlikku muudatust), kohustuslikud kinnitused ja jälgitavus on sageli nõutud kontrollid. Tundlikke süsteeme puudutav muudatus võib vajada konkreetsete rollide ülevaatust ja ülevaatuse kirjest saab auditi tõend. Teie väljakutse on rahuldada need kontrollid, hoides ülevaatuse kiire ja konstruktiivse, mitte muutes seda tseremooniaks.

## Põhiprintsiibid

- Vaadake üle muudatuse parandamiseks ja teadmiste jagamiseks, mitte uhkustamiseks.
- Väikesed muudatused saavad paremad ülevaatused, seega hoidke tõmbetaotlused (PR) fokuseeritud ja mõistliku suurusega.
- Ülevaatuse viivitus on kogu meeskonna kulu. Kiire läbimine hoiab kõik liikumas.
- Automatiseerige mehaaniline osa (stiil, testid, turbeskannimised), et inimesed vaataksid üle kavandi ja korrektsuse.
- Eristage blokeerivad probleemid soovitustest ja eelistustest ning öelge selgelt, kumb on kumb.
- Kritiseerige koodi, mitte inimest. Tagasiside normid määravad, kas ülevaatus ehitab usaldust või sööb seda.
- Autor vastutab selle eest, et muudatust oleks lihtne üle vaadata.

## Soovitused

### Tehke tõmbetaotlused väikesed ja hästi kirjeldatud

Hoidke iga muudatus keskendunud ühele loogilisele murele ja piisavalt väike, et seda hoolikalt üle vaadata. Suured PR-id saavad pinnapealsed ülevaatused. Andke selge kirjeldus, mis muutus, miks ja kuidas te seda kontrollisite, et ülevaatajal oleks kontekst. Jagage mehaanilised refaktoorimised ja käitumise muudatused eraldi PR-ideks, et igaühe üle oleks lihtne mõtiskleda. Hea kirjeldus on autori suurim üksik panus ülevaatuse kvaliteeti.

### Kehtestage ülevaatuse standardid ja kontrollnimekirjad

Pange kirja, mida ülevaatajad peaksid otsima: korrektsus, sobivus kavandiga, testide piisavus, turbe mõjud, loetavus ja standardite järgimine. Kerge kontrollnimekiri hoiab ülevaatused järjepidevad ja takistab olulisi mõõtmeid läbi lipsamast, muutmata ülevaatust linnukeste tegemiseks. Määratlege, mis vajab ülevaatust, kes võib kinnitada ja milliseid rollipõhiseid kinnitusi tundlikud alad vajavad.

### Seadke ja jälgige ülevaatuse viivituse norme

Leppige kokku sihtläbimisaeg, näiteks vastamine tööpäeva jooksul, ja tehke ülevaatusest päeva esmajärguline osa, mitte midagi viimaseks pressitut. Pikad ülevaatuse järjekorrad seiskavad tarne ja ahvatlevad insenere liiga suurte kuhjatud muudatuste poole. Jälgige aega esimese ülevaatuseni ja ühendamiseni ning käsitlege püsivat viivitust parandatava protsessiprobleemina, mitte isikliku läbikukkumisena.

### Automatiseerige kõik mehaaniline

Käivitage vormindamine, [lintimine](https://en.wikipedia.org/wiki/Lint_(software)), testid ning turbe ja sõltuvuste skannimine [pidevas integratsioonis](https://en.wikipedia.org/wiki/Continuous_integration) (CI), et ülevaatajad ei kulutaks neile kunagi tähelepanu. Hoidke inimlik ülevaatus asjadele, mida masinad ei suuda hinnata: kas kavand on õige, kas lähenemine sobib süsteemi, kas testid on sisukad ja kas kood on hiljemgi mõistetav.

### Kasutage paaris- ja rühmaprogrammeerimist seal, kus need sobivad

Kasutage [paarisprogrammeerimist](https://en.wikipedia.org/wiki/Pair_programming), kus kaks inseneri kirjutavad koodi koos ühes tööjaamas, keerukaks või kõrge riskiga tööks, sisseelamiseks ja teadmiste edasiandmiseks. See on pidev ülevaatus ja muudab eraldi ülevaatuse sammu sageli tarbetuks. Kasutage [rühmaprogrammeerimist](https://en.wikipedia.org/wiki/Mob_programming), kus kogu meeskond töötab korraga ühe ülesande kallal, kriitiliste kavandamisotsuste jaoks või keerulise ala teadmiste levitamiseks meeskonnas. Mõelge neist kui asünkroonse ülevaatuse täiendustest, valituna konteksti järgi, mitte kõikjal nõutavate asendustena.

### Võtke automaatne ja tehisaru abil ülevaatus ettevaatlikult kasutusele

Kasutage automaatseid ülevaatuse tööriistu ja tehisaru assistente levinud probleemide tabamiseks, parenduste soovitamiseks ja ülevaataja koormuse kergendamiseks, kuid käsitlege nende väljundit sisendina, mitte autoriteedina. Tehisaru ülevaatus on hea pinnaprobleemides ja järjepidevuses ning kehv sügavas kavandamisotsustuses ja süsteemi kontekstis. Hoidke iga kinnituse eest vastutav inimene, eriti turbetundlike ja vastavusega seotud muudatuste puhul.

### Seadke konstruktiivse tagasiside normid

Seadke normid, mis hoiavad tagasiside konkreetse, lahke ja koodile keskendunud. Julgustage ülevaatajaid küsima, mitte käsutama, selgitama taotluse põhjendust ja kiitma head tööd. Märgistage blokeerivad mured ja valikulised soovitused selgelt (näiteks mitteblokeerivate märkuste eesliitega). Need normid otsustavad, kas ülevaatus tugevdab meeskonda või kasvatab meelepaha.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Asünkroonne PR ülevaatus | Paindlik; dokumenteeritud; skaleerub ajavööndites | Viivitus; kaotab nüansi; võib tunduda vastanduv |
| Paarisprogrammeerimine | Pidev ülevaatus; kiire teadmiste edasiandmine; kõrge kvaliteet | Kaks inimest ühe ülesande kallal; väsitav; raskem planeerida |
| Rühmaprogrammeerimine | Kogu meeskonna joondumine; levitab sügavat teadmist | Kogumina kallis; mitte rutiinseks tööks |
| Kohustuslik mitme ülevaatajaga | Tugev kindlus; vastavussõbralik | Aeglasem; hajutab vastutust; järjekorra surve |
| Tehisaru abil ülevaatus | Kiire, väsimatu levinud probleemides; vähendab koormust | Jätab tähele panemata süsteemi konteksti; liigne usaldus annab valekindluse |

Tuumpinge on põhjalikkus kiiruse vastu. Sügavam ülevaatus tabab rohkem, kuid aeglustab tarnet ja võib autoreid frustreerida. Kiirem ülevaatus hoiab voogu, kuid riskib pinnapealsusega. Läbipääs on sobitada ülevaatuse sügavus muudatuse riskiga, nii et triviaalsed muudatused saavad kerge ja riskantsed sügava ülevaatuse, ning automatiseerida mehaaniline töö, et inimlik pingutus koonduks sinna, kus see loeb.

## Küsimused meeskonnaga arutamiseks

1. **Mis on ühe tõmbetaotluse jaoks liiga suur ja kas eraldate mehaanilised refaktoorimised käitumise muudatustest?** See peatükk ütleb otse, et suured PR-id saavad pinnapealsed ülevaatused ja et autor omab ülevaadatavust, ning palub eraldada refaktoorimised käitumise muudatustest, et igaühe üle oleks lihtne mõtiskleda. Suures meeskonnas garanteerib hiiglaslik PR templi, mis annab valekindluse, lastes päris defektid läbi. Tooge tõendid: PR suuruste jaotus ja kuidas ülevaatuse sügavus erinevuse kasvades langeb. Leppige kokku praktiline suurusenorm ja harjumus maandada puhtad refaktoorimised loogikamuudatustest eraldi, et ülevaataja suudaks tegelikult iga muudatust peas hoida. See üks distsipliin tõstab iga järgneva ülevaatuse kvaliteeti.

2. **Kuidas eristate blokeerivat vastuväidet valikulisest soovitusest ja kas seda tava tegelikult kasutatakse?** Peatükk palub eristada blokeerivad probleemid eelistustest ja öelda selgelt, kumb on kumb, ning märgib eelistuse peale blokeerimise söövitavaks antimustriks. Ilma ühise tavata loetakse ülevaataja stiiliarvamust nõutud muudatusena, mis kasvatab meelepaha ja aeglustab tarnet kogu meeskonnas. Tooge näiteid hiljutistest ülevaatustest, kus eelistus seiskas ühendamise, konkreetse signaalina. Võtke kasutusele kerge märk, näiteks eesliide mitteblokeerivatele märkustele, et autorid teaksid kohe, mida tuleb muuta ja mis on soovitus. See hoiab ülevaatuse keskendunud korrektsusele ja kavandile, mitte maitsele.

3. **Kes peab kinnitama turbetundliku või vastavusega seotud koodi muudatused ja kuidas seda marsruutimist jõustatakse?** See peatükk kirjeldab rollipõhiseid kinnitusi, koodi omandi reegleid ja vastutuste lahusust, kus ükski inimene ei kontrolli üksinda tervet tundlikku muudatust, kinnitusega, mis salvestatakse auditi tõendina. Suurettevõtetes ja riigiasutustes on need nõutud kontrollid ning risk on, et need jäetakse vahele või muutuvad pudelikaelaks, mis tarne külmutab. Tooge signaal: millised moodulid on tundlikud ja kas omandireeglid suunavad need muudatused praegu automaatselt õigete kinnitajate juurde. Kodeerige marsruutimine koodi omandi konfiguratsiooni ja ühendage see automaatsete kontrollide ja väikeste muudatustega, nii et kontroll on täidetud ilma inimliku väravavahtimise järjekorrata. Otsustage see teadlikult, mitte ärge avastage lünka auditi käigus.

4. **Millise ülevaatuse viivituse sihi olete tegelikult kokku leppinud ja kas te mõõdate ja jõustate seda või on see vaid püüdlus?** Peatükk käsitleb ülevaatuse viivitust kogu meeskonna kuluna ja palub jälgida aega esimese ülevaatuseni ja ühendamiseni, käsitledes püsivat viivitust protsessiprobleemina, mitte isikliku läbikukkumisena. Suures meeskonnas maksustab omanikuta ülevaatuse järjekord vaikselt kõiki: autorid koondavad ootamise vältimiseks suuremaid muudatusi, need saavad siis pinnapealsemad ülevaatused ja tarne läbimisaeg triivib üles ilma üksiku süüdlaseta. Vastukaal on, et kõva viivituse siht võib suruda ülevaatajaid pealiskaudsele lugemisele, nii et kiirust ja sügavust tuleb tasakaalustada, mitte pimesi vahetada. Tooge tõendid: praegune jaotus ajast esimese ülevaatuseni, kuidas see erineb meeskonniti ja muudatuse suuruse järgi ning kus ülevaatused kõige kauem seisavad. Suurettevõtetes ja riigiasutustes siduge siht voomõõdikutega, mida juhtkond juba jälgib, sest kohustuslik mitme ülevaataja kontroll ilma viivitusnormita muutub pudelikaelaks, mis tarne külmutab ja ahvatleb inimesi kontrollist üldse mööda minema.

5. **Milliste muudatuste puhul usaldate automaatset ja tehisaru abil ülevaatust ning kus peab inimene vastutavaks jääma?** Peatükk ütleb, et tehisaru ülevaatuse väljundit tuleks käsitleda sisendina, mitte autoriteedina: tugev pinnaprobleemides ja järjepidevuses, nõrk sügavas kavandamisotsustuses ja süsteemi kontekstis, iga kinnituse eest vastutava inimesega. Selge piirita triivib suur meeskond liigsesse usaldusse, kus roheline roboti kommentaar loetakse läbitud ülevaatuseks ja päris kavandi- ja turberiskid libisevad valekindluse all läbi. Vastassuunaline tõmme on, et tehisaru ülevaatus tõesti kergendab koormust ja tabab levinud defekte väsimatult, nii et selle keelamine raiskab hoova. Tooge tõendid: kus automaatsed soovitused on tabanud päris probleeme, kus tootnud müra ja milliseid muudatuste tüüpe (turbetundlikud, vastavusega seotud, arhitektuursed) te kunagi ei laseks masinal üksi kinnitada. Suurettevõtete ja riiklikus töös nimetage, kes kannab vastutust kinnituse eest, kui tehisaru assistent oli ahelas, sest audit küsib, kes muudatuse üle vaatas, ja „tööriist tegi“ pole vastus, mida reguleerija aktsepteerib.

6. **Kus peaks paaris- või rühmatöö asendama asünkroonse ülevaatuse ja kuidas kasutate ülevaatust teadlikult bussiteguri riski vähendamiseks?** Peatükk raamistab paaris- ja rühmaprogrammeerimise konteksti järgi valitud pideva ülevaatusena ning nimetab ülevaatust mehhanismiks, mis levitab teadmisi, nii et ühtki süsteemi osa ei mõista ainult üks inimene. Vaikimisi jäetuna teadmised koonduvad: sama ekspert vaatab üle iga alamsüsteemi muudatuse, ülevaatus muutub templiks, sest keegi teine ei suuda teda vaidlustada, ja bussiteguri risk kasvab just seal, kus süsteem on kõige kriitilisem. Vastukaal on kulu, sest rühmatöö kulutab kogu meeskonna aega ja paaristöö seob kaks inseneri, nii et seda ei saa kõikjal nõuda. Tooge tõendid: millistel moodulitel on ainult üks usutav ülevaataja, kus sisseelamine seiskub ja kus keeruline ala saaks kasu otsesessioonist kommentaaride lõimede asemel. Suures või avalikus organisatsioonis käsitlege teadlikku teadmiste levitamist riskijuhtimisena, sest pikaealine süsteem, mille kriitilised osad sõltuvad ühest inimesest, on käitus- ja järjepidevuskohustus, mitte pelgalt personali ebamugavus.

## Sektori vaade

**Idufirma.** Kolme-nelja inseneriga hoidke ülevaatus kerge: ühe meeskonnakaaslase kinnitus väikesele tõmbetaotlusele, mehaanilised kontrollid CI-s ja mitte ühtki kohustuslikku teist ülevaatajat, kes ühendamist seiskaks. Päris eesmärk on vähem vastavus kui tagada, et süsteemi iga osa mõistab rohkem kui üks inimene, seega tehke riskantsetes tükkides paaristööd ja käsitlege seda sisseelamisena. Ärge ehitage rasket koodi omandi marsruutimist, millest kiiresti välja kasvate; väikeste hästi kirjeldatud muudatuste ühine norm ostab suurema osa kasust peaaegu tasuta.

**Väikeettevõte.** Tõenäoliselt pole teil ülevaatuse tööriistade spetsialisti, seega toetuge sellele, mida majutusplatvorm (näiteks hallatav Git teenus) kohe karbist pakub, mitte kohandatud automaatika ehitamisele. Ostke lintimise, testimise ja turbeskannimise integratsioonid, mitte ärge neid ise hooldage, et teie vähesed insenerid kulutaksid napid ülevaatuse minutid kavandile ja korrektsusele. Hoidke üks lihtne reegel, iga muudatus saab veel ühe silmapaari, ja hoiduge lisamast protsessi, mida teil pole kedagi hooldada.

**Suurettevõte.** Väljakutse on järjepidevus paljude meeskondade vahel: ühised standardid, tundlikke muudatusi õigete kinnitajate juurde suunavad koodi omandi reeglid ja auditi tõendina salvestatavad rollipõhised kinnitused. Automatiseerige mehaanilised kontrollid kogu organisatsioonis, et inimlik ülevaatus keskenduks kavandile, ja jälgige ülevaatuse viivitust voomõõdikuna, et kohustuslikud mitme ülevaataja kontrollid vaikselt pudelikaelaks ei muutuks. Sobitage ülevaatuse sügavus muudatuse riskiga dokumenteeritud poliitikaga, nii et triviaalsed muudatused püsivad kiired, samas kui kõrge riskiga saavad vastutuste lahususe ja sügavama uurimise.

**Riigisektor.** Muudatuste ohjamine on sageli kohustuslik: iga tootmismuudatuse vaatab üle ja kinnitab keegi peale autori ning kirje säilitatakse auditi tõendina vastutuste lahususe nõuete täitmiseks. Eelistage läbipaistvat jälgitavat rada, kes kirjutas, kes kinnitas ja millised kontrollid läbiti, ning investeerige automaatikasse ja väikestesse sagedastesse muudatustesse, et kontroll ei külmutaks tarnet. Kui ülevaatuse tööriistu hangitakse, nõudke eksporditavaid auditilogisid ja vältige lukustust, sest tõendid peavad elama mis tahes üksikust tarnijast kauem ja pidama vastu avalikule kontrollile.

## Näited

**Idufirma.** Nelja inseneriga idufirma hoiab iga tõmbetaotluse väikesena ja küsib enne ühendamist ühe meeskonnakaaslase kinnitust, vähem vastavuse kui selle tagamiseks, et ükski inimene ei oleks ainus, kes mõistab mõnda süsteemi osa. CI käivitab vormindaja ja testid, nii et inimesed kulutavad oma vähesed ülevaatuse minutid kavandile ja korrektsusele, mitte tühikutele. Kui meeskond kohtab maksevoo keerulist tükki, teevad kaks neist selle kallal paaris, mitte ei vaheta asünkroonseid kommentaare, mis on ühtlasi uusima töötaja sisseelamine.

**Suurettevõte.** Suur tarkvarafirma nõuab igale muudatusele vähemalt ühte kinnitavat ülevaatust, pluss teist kinnitust muudatustele koodi omandi reeglitega tuvastatud turbetundlikes moodulites. CI hoolitseb kõigi stiili ja testikontrollide eest, nii et ülevaatajad keskenduvad kavandile ja korrektsusele. Meeskond jälgib aega esimese ülevaatuseni ja käsitleb tõusvat mediaani signaalina koormuse ümberjaotamiseks. Uued insenerid elatakse sisse paaristööga, mis lühendab nende teed sõltumatu panustamiseni.

**Riigisektor.** Rangete muudatuste ohjamise nõuete all töötav riiklik asutus nõuab, et iga tootmismuudatuse vaataks üle ja kinnitaks keegi peale autori ning kinnitus salvestataks auditiks. Et see kontroll ei muutuks pudelikaelaks, investeerib asutus automaatkontrollidesse ja väikestesse sagedastesse muudatustesse ning seab samapäevase ülevaatusele vastamise normi. Ülevaatuse rada, mis katab, kes kirjutas, kes kinnitas ja millised kontrollid läbiti, saab iga väljalaske vastavuse tõendite osaks, täites vastutuste lahususe nõuded tarnet külmutamata.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Koodiülevaatus tasub end kolmes valuutas: enne tootmist tabatud defektid, meeskonnas levitatud teadmised ja ajas automaatselt ülal hoitavad standardid. Defekti tabamine ülevaatusel on palju odavam kui tootmises ning teadmiste jagamise kasu vähendab võtmeisiku riski, mis võib muidu organisatsioonile kallilt maksma minna, kui keegi lahkub. Ülevaatus on ka kultuuri edasiandmise mehhanism, mis hoiab kasvava meeskonna sidusana.

Ülevaatuse kulu on inseneride aeg ja veidi viivitust, mida mõlemat saab heade tavadega juhtida. *Mitte* ülevaatamise või halvasti ülevaatamise kulu hõlmab tootmisdefekte, eraldatud teadmisi, ebajärjekindlat koodi ning reguleeritud keskkondades läbikukkunud auditeid ja vastavusleide. Liiga raskel ülevaatusel on oma päris kulu: pikad järjekorrad, ülepaisutatud kogumid, demoraliseeritud insenerid. Juhtkonnale põhjendamiseks siduge ülevaatuse tavad muudatuste ebaõnnestumise määra, tarne läbimisaja ja sisseelamise kiirusega ning jälgige ülevaatuse viivitust selge voomõõdikuna.

## Antimustrid ja lõksud

- **Tempel:** kinnitused ilma päris uurimiseta, mis annavad valekindluse ja rahuldavad vaid kontrolli tähte.
- **Hiiglaslik PR:** tuhanded read, mida saab vaid pealiskaudselt vaadata, garanteerides pinnapealse ülevaatuse.
- **Ainult norimise ülevaatus:** keskendumine pisiasjadele, jättes tähele panemata kavandi ja korrektsuse, sageli sellepärast, et mehaanilised kontrollid pole automatiseeritud.
- **Ülevaatus väravavahtimisena:** ülevaatuse kasutamine võimu näitamiseks või teiste blokeerimiseks, mis mürgitab koostööd.
- **Aeglane järjekord:** päevi seisvad ülevaatused, mis seiskavad tarne ja julgustavad kuhjamist.
- **Tehisaru ülevaatuse liigne usaldamine:** automaatsete soovituste pidamine autoriteetseks ja inimliku otsustuse loobumine riskantsete muudatuste puhul.
- **Eelistuse peale blokeerimine:** isiklike stiiliarvamuste esitamine nõutud muudatustena, eristamata neid päris defektidest.

## Küpsusmudel

- **Tase 1, algatamine:** ülevaatus on juhuslik ja reaktiivne. Seda jäetakse sageli vahele või tehakse ebajärjekindlalt, mehaanilised probleemid domineerivad kommentaarides, tagasiside norme pole ja kinnituse rada on juhuslik, mitte teadlik.
- **Tase 2, arendamine:** põhilised ülevaatuse tavad on olemas, kuid erinevad meeskonniti. Ülevaatus on mõnes kohas nõutud ja teises aeglane või valikuline, automatiseerimine on osaline ning tõmbetaotluste suurus ja kvaliteet kõiguvad laialt ilma ühise ootuseta.
- **Tase 3, standardimine:** standardid on dokumenteeritud ja jõustatud kogu organisatsioonis. Väikesed keskendunud PR-id, automaatne vormindamine, lintimine, testid ja turbeskannimine CI-s, selged kontrollnimekirjad, selge blokeeriva ja soovitusliku eristamise tava ning tundlikke muudatusi õigete kinnitajate juurde suunavad koodi omandi reeglid.
- **Tase 4, juhtimine:** ülevaatust mõõdetakse ja juhitakse lähtetaseme suhtes. Aega esimese ülevaatuseni, aega ühendamiseni, ülevaatuse sügavust muudatuse riski suhtes, defektide läbilipsamise määra ja muudatuste ebaõnnestumise määra jälgitakse; püsivat viivitust käsitletakse protsessiprobleemina ning andmed juhivad, kus ülevaatajate koormust ümber jaotada ja kus kontrollid aeglustavad tarnet kindlust lisamata.
- **Tase 5, orkestreerimine:** ülevaatust täiustatakse pidevalt ja see on lõimitud kogu organisatsioonis. Sügavus kohaneb muudatuse riskiga, paaris-, rühmatööd ja tehisaru abi kasutatakse teadlikult koos vastutava inimesega, teadmiste levikut ja bussiteguri riski juhitakse sihipäraselt ning ülevaatus parandab mõõdetavalt kvaliteeti, tarne voogu ja sisseelamist.

## Arutelumõtted

- Milline on teie meeskonnale õige ülevaatuse viivituse siht ja mis takistab seda tabamast?
- Kuidas sobitada ülevaatuse sügavus muudatuse riskiga, lisamata bürokraatiat?
- Kus ületavad paaris- või rühmatöö teie kontekstis asünkroonset ülevaatust?
- Kui palju tohiks tehisaru abil ülevaatust usaldada ja milliste muudatuste puhul?
- Kuidas hoida ülevaatuse tagasiside konstruktiivne, kui meeskond kasvab ja mitmekesistub?
- Kuidas täita vastavuse kinnitusnõuded pudelikaelu tekitamata?

## Põhijäreldused

- Hoidke tõmbetaotlused väikesed ja hästi kirjeldatud; autor omab ülevaadatavust.
- Automatiseerige mehaaniline, et inimesed vaataksid üle kavandit, korrektsust ja teste.
- Jälgige ja juhtige ülevaatuse viivitust kogu meeskonna voo kuluna.
- Sobitage ülevaatuse sügavus muudatuse riskiga ja eristage blokeerivad probleemid eelistustest.
- Kasutage paaris-, rühmatööd ja tehisaru abi konteksti sobivate täiendustena, hoides inimese vastutavana.

## Viited ja lisalugemine

- Karl Wiegers, *Peer Reviews in Software: A Practical Guide*
- Google, *Engineering Practices: How to Do a Code Review* (viitenäitena)
- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate: The Science of Lean Software and DevOps*
- Kent Beck, *Extreme Programming Explained* (paarisprogrammeerimisest)
- Woody Zuilli kirjutised rühmaprogrammeerimisest
- Michael Lopp, *Managing Humans* (inseneride koostööst)
