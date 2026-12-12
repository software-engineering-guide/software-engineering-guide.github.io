# 8.4 Platvormiinseneeria ja arendajakogemus

## Ülevaade ja motivatsioon

[Platvormiinseneeria](https://en.wikipedia.org/wiki/Platform_engineering) on distsipliin, mis ehitab ja käitab siseprodukti, sisemist arendajaplatvormi (IDP), mida teised insenerid kasutavad oma tarkvara ehitamiseks, tarnimiseks ja käitamiseks. Selle asemel et iga meeskond koostaks oma torustikke, taristut ja tööriistu nullist, pakub pühendatud platvormimeeskond kureeritud iseteenindusvõimekusi hästi toetatud „kuldsete radade“ kaudu, mis on arvamuslikud, toetatud marsruudid mõistlike vaikeväärtustega sisse küpsetatud. [Arendajakogemus](https://en.wikipedia.org/wiki/Developer_experience) (DevEx) on tihedalt seotud mure, kuidas on olla insener organisatsioonis: kui lihtsalt ja kiiresti saab arendaja minna ideest töötava tarkvarani ning kui palju hõõrdumist teel on.

Suurte meeskondade jaoks loeb see, sest [kognitiivne koormus](https://en.wikipedia.org/wiki/Cognitive_load) ja hõõrdumine ei skaleeru sujuvalt. Kui teil on palju meeskondi, kasvab tööriistade, süsteemide ja otsuste arv, mida iga insener peab žongleerima, jätkuvalt. Peagi läheb suur osa nende ajast taristu torustikule ja koordineerimisele, mitte väärtuse tarnimisele. Ilma platvormita lahendab iga meeskond samu probleeme, nagu varustamine, juurutamine, jälgitavus ja vastavus, ebajärjekindlalt ja korduvalt. Hea platvorm neelab selle jagatud keerukuse. Meeskonnad saavad seejärel keskenduda oma valdkonnale, päritades samal ajal organisatsiooni standardid turbe, töökindluse ja kulu osas.

Ettevõtte ja valitsuse asjakohasus on kõrge, sest need organisatsioonid ühendavad mastaabi range valitsemisega. Platvorm on loomulik koht vastavuse, turbe ja auditinõuete kodeerimiseks üks kord, sillutatud teedena, mida meeskonnad vaikimisi järgivad. See võidab ootuse, et iga meeskond tõlgendab ja teostab poliitikat ise õigesti. See muudab valitsemise hõõrdumise allikast tavalise töövoo nähtamatuks omaduseks, täpselt seda, mida suured reguleeritud organisatsioonid vajavad kiiresti liikumiseks kontrolli kaotamata.

## Põhiprintsiibid

- Käsitlege platvormi tootena kasutajate, teekaardi ja mandaadiga omaksvõtt teenida, mitte sundida.
- Pakkuge kuldseid radu: arvamuslikke, hästi toetatud marsruute, mis teevad õige viisi lihtsaks viisiks.
- Tehke võimekused iseteenindusega, et meeskonnad ei ootaks pileteid ja inimlikke üleandmisi.
- Sillutage teid, mitte püstitage väravaid; ehitage sisse kaitsepiirded, mis juhendavad, blokeerimata õiguspärast tööd.
- Vähendage halastamatult rakendusarendajate kognitiivset koormust.
- Mõõtke arendajakogemust ja tootlikkust tasakaalustatud, mitmemõõtmeliste signaalidega.
- Hoidke kuldsed rajad valikulisena, kuid nii headena, et meeskonnad neid valivad.

## Soovitused

### Ehitage platvorm tootena

Kõige olulisem nihe on käsitleda platvormi tootena, mis teenindab sisemisi kliente, mitte ülalt peale surutud kohustusliku standardina. Praktikas tähendab see arendajate vajaduste mõistmist uurimise ja tagasiside kaudu, teekaardi hooldamist, omaksvõtu ja rahulolu mõõtmist ning vastutamist kogemuse eest. Platvorm, mida meeskonnad on sunnitud kasutama, kuid mis neid aeglustab, saab vihatud ja selle ümber minnakse. Platvorm, mis tõeliselt muudab meeskonnad kiiremaks, levib mainega. Kvaliteediga teenitud omaksvõtt on platvormi edu kõige tõelisem mõõt.

### Pakkuge kuldseid radu ja sillutatud teid

Määratlege kuldsed rajad levinud teekondade jaoks: uue teenuse loomine, selle juurutamine, andmebaasi lisamine, jälgitavuse ühendamine, vastavusnõuete täitmine. Kuldne rada on toetatud, arvamuslik, otsast lõpuni marsruut mõistlike vaikeväärtustega sisse küpsetatud. Mööda neid radu põimige kaitsepiirded, see tähendab turbeskaneerimine, poliitikakontrollid ja parimad praktikad, nii et rada järgiv meeskond on automaatselt vastav ja turvaline. Eesmärk on lihtne: lihtsaim viis midagi teha peaks olema ka õige, ohutu ja vastav viis. Hoidke rajad valikulisena, et meeskonnad tõeliselt ebatavaliste vajadustega saaksid kõrvale kalduda. Kuid tehke rajad piisavalt veenvaks, et enamik meeskondi iial ei taha.

### Pakkuge tõelist iseteenindustaristut

Kõrvaldage pilet-ja-oota üleandmised, eksponeerides taristut ja võimekusi iseteenindusliideste kaudu: portaal, käsurea tööriist, API või malli hoidlad. Arendaja peaks saama minutitega varustada vastava keskkonna, püstitada uue teenuse mallist või taotleda andmebaasi, esitamata taotlust ja ootamata päevi teise meeskonna peale. Iseteenindus on see, mis muudab platvormi kitsaskohast kiirendiks. Ja see töötab ainult sellepärast, et aluseks olevad kaitsepiirded teevad iseteeninduse ohutuks.

### Pakkuge arendajaportaale, teenusekatalooge ja tulemuskaarte

Arendajaportaal annab teile ühe klaasiakna: kõigi teenuste kataloogi nende omanike, dokumentatsiooni, sõltuvuste ja tervisega. Teenusekataloogid teevad omandi ja arhitektuuri leitavaks. See on hindamatu mastaabis, kus keegi ei saa kogu süsteemi oma peas hoida. Tulemuskaardid mõõdavad iga teenust standardite vastu, nagu testikatvus, turbehoiak, valverõõmsus ja dokumentatsioon, ning annavad meeskondadele selge, objektiivse pildi, kus nad seisavad ja mida parandada. Koos vähendavad need tööriistad aega, mille insenerid kulutavad teabe otsimisele, ja need selgitavad vastutust.

### Mõõtke arendajakogemust tasakaalustatud raamistikega

Vastupanege ühenumbrilistele tootlikkusmõõdikutele. Neid on lihtne mängida ja need eksitavad. Kasutage mitmemõõtmelisi raamistikke, nagu SPACE (rahulolu ja heaolu, jõudlus, tegevus, suhtlus ja koostöö, tõhusus ja voog), et haarata arendajakogemuse tegelik tekstuur. Kombineerige uuringute tajuandmeid tööriistade süsteemiandmetega. Jälgige tarnemõõdikuid, nagu etteaeg ja juurutuste sagedus, koos arendajate meeleoluga. Eesmärk on mõista ja eemaldada hõõrdumist, mitte järjestada üksikisikuid. Mõõtmine, mis tundub jälgimisena, õõnestab usaldust, millest platvorm sõltub.

### Vähendage kognitiivset koormust esmajärgu eesmärgina

Kognitiivne koormus, kogu vaimne pingutus, mida arendaja peab oma töö tegemiseks kulutama, on peidetud maks, mida platvormid on loodud vähendama. Minimeerige tööriistade, mõistete ja kontekstivahetuste arvu, mida rakendusarendaja peab valdama. Pakkuge mõistlikke vaikeväärtusi, et meeskonnad teeksid vähem madala väärtusega otsuseid. Struktureerige omandit nii, et iga meeskond omab süsteemi piiritletud, mõistetavat osa. Iga platvormifunktsiooni hindamisel esitage üks küsimus: kas see vähendab või suurendab koormust meeskondadele, kes seda kasutavad?

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused | Parim sobivus |
|---|---|---|---|
| Platvorm tootena (vabatahtlik) | Teenib omaksvõtu; jääb kasulikuks | Aeglasem täieliku katvuseni jõudmisel | Enamik organisatsioone |
| Kohustuslik platvorm | Kiire standardimine | Pahameel; kõrvalpõiked | Ainult tugevad valitsemisvajadused |
| Portaali/platvormi ostmine | Kiirem väärtuseni | Vähem kohandatud; litsentsikulu | Meeskonnad, kes tahavad hea alguse |
| Ehitamine sisemiselt | Sobib täpsetele vajadustele | Kõrge ehitus- ja hoolduskulu | Suured, eristuvad organisatsioonid |
| Ainult jäigad kuldsed rajad | Maksimaalne järjepidevus | Blokeerib õiguspärased äärejuhtumid | Väga ühtlased töökoormused |
| Paindlikud rajad pääsuluukidega | Tasakaalustab järjepidevuse ja autonoomia | Mõningast lahknemist hallata | Mitmekesised meeskonnavajadused |

Põhipinge on standardimine versus autonoomia. Liiga vähe standardimist ja iga meeskond leiutab ratta ebajärjekindlalt uuesti. Liiga palju ja te lämmatate meeskondi, kelle vajadused tõeliselt erinevad. Platvorm-kui-toode filosoofia lahendab selle, tehes standardimise atraktiivseks, mitte kohustuslikuks. Teine päris kompromiss on ehitamine versus ostmine. Sisemise platvormi ehitamine sobib teie täpsetele vajadustele, kuid kannab olulist jätkuvat kulu. Olemasolevate tööriistade kasutuselevõtt kiirendab väärtust mõningase kohandamise hinnaga.

## Küsimused meeskonnaga arutamiseks

1. **Kuidas te teate, et platvorm vähendab kognitiivset koormust, mitte ei lisa lihtsalt veel ühte tööriista õppimiseks?** Kognitiivne koormus on kogu vaimne pingutus, mida insener töö tegemiseks kulutab, ja platvorm, mis lisab mõisteid ja kontekstivahetusi, võib seda halvendada isegi muljetavaldavana näimise ajal. Võtke iga funktsiooni jaoks kasutusele üks test: kas see vähendab või suurendab koormust meeskondadele, kes seda kasutavad? Mastaabis on see otsustav, sest platvorm asub sadade inseneride ees ja segadusse ajav abstraktsioon maksustab neid kõiki iga päev. Tooge tõendeid: mitut tööriista ja portaali arendaja muudatuse tarnimiseks puudutab, uue töötaja aeg esimese juurutuseni ja kvalitatiivne tagasiside selle kohta, kus inimesed kinni jäävad. Kui platvorm kasvatab tööriistaketti, selle asemel et seda kahandada, olete ehitanud maksu, mitte sillutatud tee.

2. **Milliseid standardeid teie tulemuskaardid jõustavad ja mis tegelikult juhtub teenusega, mis saab halva skoori?** Tulemuskaardid mõõdavad iga teenust ootuste vastu, nagu testikatvus, turbehoiak, valverõõmsus ja dokumentatsioon, ning nende väärtus variseb kokku, kui punane skoor ei kanna tagajärge. Otsustage, kas tulemuskaardid on puhtalt soovituslikud, toidavad ülevaatust või väravdavad teatud võimekusi, ja otsustage, kes omab standardeid. Reguleeritud organisatsioonides saavad tulemuskaardid anda järelevalveasutustele pideva nähtavuse vastavusseisundisse, asendades käsitsi aruandluse, seega teie seatud latt loeb. Tooge oma standardite mustandid ja valim päris teenuseid nende vastu skoorituna ning arutage, kus meeskonnad õiguspäraselt vastu hakkaksid. Tulemuskaart, mille põhjal keegi ei tegutse, on armatuurlaud; tulemuskaart, mis on seotud selgete ootustega, muudab käitumist.

3. **Kas käitate platvormi päris tootena teekaardi, kasutajauuringu ja omaksvõtu mõõdikutega või kohustusena?** Selle peatüki keskne kihlveo on, et standardimine peaks olema atraktiivne, mitte sunnitud, ja see peab paika ainult siis, kui käsitlete sisemisi insenere klientidena, kelle peate võitma. Otsustage, kes mängib platvormi tootejuhti, kuidas koguda arendajate vajadusi ja millised omaksvõtu ja rahulolu numbrid defineerivad edu. Suurte organisatsioonide jaoks on kohustus ahvatlev, sest see standardib kiiresti, kuid see tekitab kõrvalpõikeid ja pahameelt, kui tööriistad inimesi aeglustavad. Tooge praegused vabatahtliku omaksvõtu määrad, rahulolu signaalid ja peamised hõõrdepunktid, millest meeskonnad täna teatavad. Kui meeskonnad hülgaksid platvormi hetkel, kui kohustus tühistatakse, ei ole te toodet ehitanud, olete ehitanud poliitika.

4. **Kui meeskond jõuab kuldse raja servani, mis on pääsuluuk ja kes otsustab, kas rada laiendada või joont hoida?** Kuldne rada on toetatud, arvamuslik marsruut mõistlike vaikeväärtustega ja selle väärtus tuleb sellest, et enamik meeskondi jääb sellele, ometi muutub exitita rada väravaks, mis tõukab tõeliselt ebatavalise töö platvormilt täielikult välja. Leppige ette kokku, kuidas meeskond taotleb kõrvalekallet, kes selle üle vaatab ja kuidas eristate ühekordset erandit signaalist, et rada ise peaks muutuma. Suure organisatsiooni jaoks on see vahe selle vahel, kas platvorm neelab mitmekesisust või killustub varjutööriistadeks hetkel, kui meeskond tunneb end blokeerituna. Tooge praegune arv meeskondadest, kes on rajalt lahkunud, nende toodud põhjused ja kui kaua erandi kinnitamine võtab. Ettevõtte ja valitsuse keskkondades siduge iga pääsuluuk vastavuskontrollidega, mida see möödub, nii et kõrvalekalle sillutatud teelt ei muutuks vaikselt kõrvalekaldeks turbe- või akrediteerimisbaasist.

5. **Kas ehitate platvormi ise või ostate selle ja kas olete mõlema tee jätkuva kulu ausalt hinnastanud?** Platvorm on ise elutsükliga toode ja ehitamise-versus-ostmise valik seab teie kulustruktuuri aastateks: sisemine portaal sobib teie täpsetele vajadustele, kuid nõuab rahastatud meeskonda selle hooldamiseks, samal ajal kui ostetud platvorm jõuab väärtuseni kiiremini litsentsimise ja täiuslikuks mitte kunagi saava sobivuse hinnaga. Otsustage, millised võimekused on piisavalt eristuvad ehitamiseks ja millised on kaubad, mida peaksite ostma, ning vaadake see joon üle, kui tarnijad küpsevad. Suure meeskonna jaoks on panused võimendus: vale ehitusotsus uputab napid vanemad insenerid torustikku, mida toode oleks käsitlenud, samal ajal kui vale ostuotsus lukustab sadu arendajaid kellegi teise teekaardi külge. Tooge realistlik kogukulu hinnang iga valiku jaoks, sealhulgas hooldus, uuendused ja väljumiskulu. Ettevõtte ja valitsuse hankes lisage akrediteerimise ja andmete teisaldatavuse tingimused ning eelistage lepinguid, mis lasevad teil lahkuda, hülgamata teenusekataloogi ja tulemuskaarte, mille olete selle peale ehitanud.

6. **Kuidas platvormimeeskonda rahastatakse ja mõõdetakse suhtes arendajatega, keda see teenindab, ja mis sellega juhtub, kui eelarved karmistuvad?** Platvorm teenib oma koha võimendusega, sest väike meeskond korrutab palju suurema rakendusarendajate populatsiooni tootlikkust, kuid sama raamistus teeb sellest hõlpsa sihtmärgi, kui rahandus otsib kärpeid ja kasu on hajus, mitte omistatav ühele tooteliinile. Otsustage rahastamismudel, platvormiinseneride suhe arendajatesse, keda nad toetavad, ja kuidas kaitsete seda investeeringut tõenditega, mitte usuga. Suure organisatsiooni jaoks on alarahastatud platvorm hullem kui mitte ühtegi: meeskonnad sõltuvad sellest, see laguneb ja hõõrdumine naaseb sõltuvusega kaasa. Tooge platvormi personali arv, selle omaksvõtu ja rahulolu trend ning hinnang tagasi saadud arendajatundidele üle organisatsiooni. Valitsuse ja reguleeritud ettevõtetes raamistage platvorm kohana, kus vastavus on kodeeritud üks kord, nii et selle kärpimine ei säästa raha, vaid hajutab auditi- ja turbetöö uuesti iga meeskonna peale, kes peab seda nüüd käsitsi tegema.

## Sektori vaade

**Idufirma.** Käputäie inseneride ja ilma stardirajata ärge püstitage platvormimeeskonda; ehitage üks kuldse raja mallihoidla, mida uus teenus saab kloonida ja tunniga käitada. Ühendage sinna eelnevalt CI, konteineri ehitus, linting ja tervisekontroll ning laske sellel levida, sest see plaanipäraselt säästab aega, mitte sellepärast, et keegi seda kohustab. Ostke iga kaubavõimekus, mida saate, hoidke tööriistaketti väikesena ja käsitlege kognitiivset koormust, mitte katvust, kui asja, mida kaitsta.

**Väikeettevõte.** Teil pole pühendatud platvormispetsialisti ja kitsas eelarve, seega toetuge hallatud platvormile või arvamuslikule pilvepakkumisele, mitte ehitage sisemist arendajaplatvormi ise. Raamistage otsus ostmise-versus-ehitamise vahel ja vaikimisi võidab ostmine: ostetud portaal ja selle mallid annavad teie generalist-inseneridele kuldseid radu ilma meeskonnata neid hooldada. Valige tööriistad, mis on iseteenindusega ja kergesti lahkutavad, et tarnijavahetus ei jätaks teid pooleli käputäie teenustega, mida käitate.

**Suurettevõte.** Mastaap ja paljud meeskonnad teevad portfelli järjepidevuse preemiaks: rahastatud platvormimeeskond, kuldsed rajad kaitsepiiretega, iseteenindusvarustamine, teenusekataloog ja tulemuskaardid, mis teevad omandi ja kvaliteedi nähtavaks üle sadade teenuste. Käitage platvormi tootena, mis teenib vabatahtliku omaksvõtu, mitte kohustusena, mis tekitab kõrvalpõikeid, ja kodeerige turve ning vastavus üks kord sillutatud teedena, nii et valitsemine sõidab vaikimisi kaasa. Mõõtke arendajakogemust tasakaalustatud raamistikega ja kaitske platvormi rahastust tagasi saadud arendajatundidega.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad platvormi. Kodeerige kohustuslikud turbekontrollid ja akrediteerimisnõuded kaitsepiiretena mööda kuldseid radu, nii et meeskond, mis varustab iseteenindusportaali kaudu, pärib keskkonna, mis juba vastab kontrollibaasile, muutes kuudepikkuse käsitsi akrediteerimise suures osas automatiseeritud sammuks. Kasutage tulemuskaarte, et anda järelevalveasutustele pidev, auditeeritav nähtavus vastavusseisundisse, ja nõudke hankes andmete teisaldatavust ning avatud liideseid, et kataloog ja sillutatud teed, mida ehitate, ei oleks lukustatud ühe tarnija külge.

## Näited

**Idufirma.** Kaheteistkümne inimesega idufirmal pole platvormimeeskonda, seega kulutab üks vanem insener paar reedet ühe „uue teenuse“ mallihoidla ehitamisele, mis tuleb eelnevalt ühendatud CI-ga, Dockerfile'iga, lintingi ja tervisekontrolliga. Iga insener saab selle kloonida ja teenuse ettevalmistuskeskkonnas tunniga tööle panna, selle asemel et kopeerida konfiguratsiooni vanemast projektist ja aimata lünki. Mall on kuldne rada ja kuna see plaanipäraselt säästab kõigile aega, võtab kogu meeskond selle kasutusele ilma, et kellelegi seda öeldaks.

**Suurettevõte.** Suur kindlustusettevõte moodustab platvormimeeskonna, mis tarnib sisemise arendajaportaali. See kataloogib iga teenuse selle omaniku, dokumentatsiooni ja tervise tulemuskaardiga. Uued teenused luuakse kuldsete radade mallidest, mis tulevad eelnevalt ühendatud CI/CD, turbeskaneerimise, jälgitavuse ja vastavuskontrollidega. Andmebaasid ja keskkonnad varustatakse iseteenindusega portaali kaudu. Uue inseneri sisseelamisaeg langeb nädalatelt päevadele ja auditi tõendid toodetakse automaatselt, sest iga teenus järgib sama sillutatud teed. Platvormi omaksvõtt on vabatahtlik ja see levib, sest seda kasutavad meeskonnad tarnivad märgatavalt kiiremini.

**Riigisektor.** Föderaalamet, mis käitab kümneid digiteenuseid, püstitab jagatud platvormi. See kodeerib kohustuslikud turbekontrollid ja akrediteerimisnõuded kaitsepiiretena oma kuldsete radade ääres. Meeskond, mis varustab taristut iseteenindusportaali kaudu, pärib keskkonna, mis juba rahuldab kontrollibaasi. See muudab kuudepikkuse käsitsi akrediteerimisharjutuse suures osas automatiseeritud harjutuseks. Tulemuskaardid jälgivad iga teenuse vastavusseisundit, andes järelevalveasutustele pideva nähtavuse ilma käsitsi aruandluseta, ja vabastades napid spetsialistipersonali korduvast ülevaatusest.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Platvormiinseneeria ROI tuleb tagasi saadud arendajaajast ja saavutatud järjepidevusest. Kui insenerid kulutavad vähem aega taristuga võitlemisele ja teabe otsimisele, läheb rohkem nende kallist aega tooteväärtuse tarnimisele. Kiirem sisseelamine, vähem dubleeritud lahendusi ja automatiseeritud vastavus tähendavad kõik mõõdetavat võimekust ja vähenenud riski. Kuna platvorm teenindab paljusid meeskondi, võimendub iga selle täiustus üle kogu organisatsiooni.

TCO osas on kasutuselevõtu kulu päris, jätkuv investeering: rahastatud platvormimeeskond, tööriistad (ehitatud või ostetud) ja distsipliin käitada platvormi tootena pideva täiustamisega. Mitte-omaksvõtmise kulu on hajus, kuid suur: iga meeskond maksab sama taristumaksu korduvalt, ebajärjekindel turve ja vastavus, aeglane sisseelamine ning vanemad insenerid, kes kurnavad end tüütu töö peale. Juhtkonnale on juhtum parim teha võimenduse mõistes. Tagasihoidlik, hästi juhitud platvormimeeskond korrutab palju suurema rakendusarendajate populatsiooni tootlikkust ja see kodeerib valitsemise üks kord, selle asemel et toetuda sellele, et iga meeskond selle õigesti teeb.

## Antimustrid ja lõksud

- **Platvorm pealesurutud, mitte pakutud.** Platvormi kohustamine, mida arendajad ei salli, tekitab kõrvalpõikeid ja pahameelt.
- **Elevandiluutorni platvormimeeskond.** Ehitamine, mõistmata päris arendajate vajadusi, toodab tööriistu, mida keegi ei taha.
- **Väravad sillutatud teede asemel.** Kaitsepiirded, mis blokeerivad õiguspärast tööd, tõukavad meeskondi platvormist täielikult mööda minema.
- **Üks tootlikkusmõõdik.** Tootlikkuse taandamine ühele mängitavale numbrile moonutab käitumist ja erodeerib usaldust.
- **Mõõtmine jälgimisena.** DevEx-mõõdikud, mida kasutatakse üksikisikute järjestamiseks, hävitavad psühholoogilise turvalisuse, mida platvorm vajab.
- **Kuldne rada ilma pääsuluugita.** Jäigad rajad, mis ei saa tõeliste äärejuhtumite jaoks painduda, muutuvad takistusteks.
- **Alarahastatud platvorm.** Platvormi käsitlemine kõrvalprojektina näljutab seda ja garanteerib viletsa kogemuse.

## Küpsusmudel

**Tase 1: algatamine.** Platvormi pole. Iga meeskond koostab oma tööriistad ja taristu reaktiivselt, tugeva pilet-põhise üleandmise, dubleeritud lahenduste ja kõrge kognitiivse koormusega. Iga meeskond lahendab varustamise, juurutamise ja vastavuse ise, ebajärjekindlalt.

**Tase 2: arendamine.** Ilmuvad mõned jagatud tööriistad, mallid ja stardihoidlad, sageli kirglik insener ehitanud, kuid need on killustatud ja osaliselt käsitsi. Mõned meeskonnad võtavad kuldse raja kasutusele, samal ajal kui teised ignoreerivad seda, iseteenindus on piiratud ja arendajakogemust ei mõõdeta, nii et platvormi väärtus toetub anekdootidele.

**Tase 3: standardimine.** Platvormimeeskond käitab dokumenteeritud kuldseid radu, iseteenindusvarustamist, arendajaportaali teenusekataloogiga ja tulemuskaarte, rakendatuna organisatsiooni ulatuses. Turbe-, poliitika- ja vastavuskaitsepiirded on sillutatud teedesse põimitud, nii et standardne töövoog on vastav töövoog, ja samad konventsioonid kehtivad meeskondade üle, mitte ei varieeru rühmade kaupa.

**Tase 4: juhtimine.** Platvormi mõõdetakse ja kontrollitakse andmetega lähtetasemete vastu. Omaksvõttu, rahulolu, aega esimese juurutuseni, etteaega ja juurutuste sagedust jälgitakse tasakaalustatud raamistikega nagu SPACE ja kombineeritud uuringu- ning süsteemisignaalidega; tulemuskaardi tulemused toidavad ülevaatust ning kognitiivset koormust, sisseelamisaega ja tagasi saadud arendajatunde jälgitakse sihtide vastu. Otsused investeerida võimekusse või see pensionistada toetuvad tõenditele, mitte propageerimisele.

**Tase 5: orkestreerimine.** Platvorm on küps toode kõrge vabatahtliku omaksvõtuga, pidevalt täiustatud arendajate tagasisidest ja mõõdikutest ning lõimitud turbe-, vastavus- ja tarneplaneerimisega üle organisatsiooni. Kuldsed rajad kohanduvad, kui vajadused nihkuvad, valitsemine on standardse töövoo nähtamatu omadus ja platvormimeeskond rutiinselt pensionistab, asendab ja skoopib uuesti võimekusi, kui tehnoloogia ja organisatsioon arenevad.

## Arutelumõtted

- Kuidas teenite platvormile omaksvõtu ilma seda kohustamata ja millal, kui üldse, on kohustus õigustatud?
- Millised kuldsed rajad tooksid teie meeskondadele kõige rohkem väärtust esimesena?
- Kuidas mõõdate arendajakogemust nii, et see ei tunduks jälgimisena?
- Kus peaksid pääsuluugid olemas olema, et ebatavalisi meeskondi ei sunnitaks platvormilt täielikult välja?
- Milline on õige suurus ja rahastamismudel platvormimeeskonnale suhtes arendajatega, keda see teenindab?
- Kuidas otsustate, mida ehitada sisemiselt versus osta oma arendajaportaali ja tööriistade jaoks?

## Põhijäreldused

- Käitage platvormi tootena, mis teenib omaksvõtu, tehes meeskonnad tõeliselt kiiremaks.
- Pakkuge kuldseid radu ja sillutatud teid, mis teevad õige, turvalise, vastava viisi lihtsaks viisiks.
- Pakkuge tõelist iseteenindust, et meeskonnad lõpetaksid piletite ja üleandmiste ootamise.
- Kasutage portaale, katalooge ja tulemuskaarte, et teha omand, arhitektuur ja kvaliteet nähtavaks.
- Mõõtke arendajakogemust tasakaalustatud raamistikega, nagu SPACE, mitte iial ühe mängitava numbriga.
- Käsitlege kognitiivse koormuse vähendamist platvormi keskse eesmärgina.

## Viited ja lisalugemine

- Matthew Skelton ja Manuel Pais, *Team Topologies*.
- Nicole Forsgren, Margaret-Anne Storey, Chandra Maddila jt, "The SPACE of Developer Productivity" (artikkel).
- Nicole Forsgren, Jez Humble ja Gene Kim, *Accelerate*.
- Gregor Hohpe, *The Software Architect Elevator*.
- Camille Fournier, *The Manager's Path*.
- Cloud Native Computing Foundation, platvormiinseneeria valge raamat.
