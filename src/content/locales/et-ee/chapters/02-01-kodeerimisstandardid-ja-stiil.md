# 2.1 Kodeerimisstandardid ja stiil

## Ülevaade ja motivatsioon

Kodeerimisstandardid on ühised tavad, mis lasevad paljudel inimestel kirjutada koodi nagu kirjutaks seda üks hoolikas autor. Need hõlmavad nimetamist, vormindamist, failide paigutust, idioome, veakäsitlust ja meeskonna eelistatud paradigmasid. Väikeses meeskonnas võib individuaalne maitse päeva päästa. Suures meeskonnas (sajad või tuhanded insenerid, palju lepinglisi, suur voolavus) saab ebajärjekindlusest maks, mida maksate iga lugemise, iga ülevaatuse ja iga sisseelamise juures. Standardid muudavad lugematud väikesed stiilivaidlused ühekordseks otsuseks, mida masin seejärel teie eest jõustab.

Suurte organisatsioonide jaoks on panused konkreetsed. Koodi loetakse palju sagedamini kui kirjutatakse. Suurettevõtetes ja riigiasutustes võivad koodirida lugeda audiitorid, turbeülevaatajad ja hooldajad aastaid pärast autori lahkumist. Järjepidev stiil alandab selle lugemise vaimset kulu, kahandab vigade ründepinda ja teeb automaatanalüüsi usaldusväärseks nii [linterite](https://en.wikipedia.org/wiki/Lint_(software)) (tööriistad, mis märgistavad automaatselt tõenäolised vead ja stiilirikkumised), turbeskannerite kui ka [refaktoorimistööriistade](https://en.wikipedia.org/wiki/Code_refactoring) puhul. Kus kehtib regulatsioon, näiteks finantsteenustes, tervishoius, kaitses ja avaliku sektori süsteemides, on standardid ka osa tõendist, et koodibaas on hooldatav ja ohjatud.

Tänapäevane lähenemine on käsitleda stiili lahendatud ja automatiseeritud küsimusena, mitte jätkuva inimliku otsustamise asjana. Vormindajad ja linterid töötavad redaktoris, commit'i-eelsetes konksudes ja [pidevas integratsioonis](https://en.wikipedia.org/wiki/Continuous_integration) (CI), automaatses ehitus- ja testimisprotsessis, mis käivitub iga muudatusega. Masinad jõustavad stiili, nii et saate ülevaatuse tähelepanu kulutada kujundusele ja korrektsusele. Eesmärk pole ühtsus iseenda pärast. See on hõõrdumise eemaldamine: te peaksite saama liikuda teenuste ja meeskondade vahel, õppimata põhitõdesid uuesti.

## Põhiprintsiibid

- Järjepidevus lööb individuaalse eelistuse; üks kokkulepitud stiil, rakendatud kõikjal, on väärt rohkem kui „parim“ stiil ebaühtlaselt rakendatuna.
- Automatiseerige jõustamine. Tõe allikaks on vormindajad ja linterid, mitte koodiülevaatuse kommentaarid tühikute kohta.
- Optimeerige lugejale ja hooldajale, mitte algsele autorile.
- Eelistage tavasid, mida keele laiem kogukond juba kasutab, kohandatud majasisestele reeglitele.
- Tehke standard kergesti omaksvõetavaks: pakkuge ühiseid konfiguratsioone, malle ja tööriistu, mitte PDF-i, mida keegi ei loe.
- Stiilireegleid peaks olema vähe ning need peaksid olema kaitstavad ja ühemõttelised; igal reeglil on jõustamismehhanism või see on vaid soovitus.
- Nimetamine on suurima hoovaga loetavuse otsus ja väärib selget juhist.

## Soovitused

### Võtke iga keele jaoks kasutusele kanooniline stiilijuhend

Iga kasutatava keele jaoks võtke aluseks laialt tunnustatud stiilijuhend (näiteks selle keele kogukonna või tarnija juhend) ja dokumenteerige ainult teie organisatsioonile vajalikud erinevused. Ärge leiutage maja stiili nullist. Avaldage oma valik kesksel ja leitaval kohal ning versioneerige seda nagu koodi.

### Tehke vormindajad vaikimisi vaidlustamatuks

Kasutage iga keele jaoks, millel see on olemas, kindla arvamusega automaatvormindajat ühe ühise konfiguratsiooniga, mis on hoidlas. Vormindamine ei tohiks kunagi ülevaatusel üles kerkida, sest seda rakendatakse automaatselt salvestamisel ja kontrollitakse CI-s. Kui keelel pole tugevat vormindajat, valige üks linteri konfiguratsioon ja käsitlege seda samamoodi.

### Käivitage linterid jõustatud väravatena, mitte nõuandena

Konfigureerige linterid kokkulepitud reeglistikuga, laske ehitusel rikkumiste korral ebaõnnestuda ja hoidke reeglistik [versioonihalduses](https://en.wikipedia.org/wiki/Version_control), et muudatused läbiksid ülevaatuse. Eraldage automaatselt parandatavad reeglid (rakendage need automaatselt) inimlikku otsustust vajavatest (märgistage ja blokeerige). Tutvustage uusi reegleid „hoiatuse“ režiimis, puhastage järjekord ja seejärel ülendage need „veaks“.

### Jõustage mitmes kihis

Pakkuge redaktori integratsiooni koheseks tagasisideks, commit'i-eelseid konkse kohalikuks jõustamiseks ja CI kontrolle autoriteetse väravana. Mida varem rikkumise tabate, seda odavam see on. CI peab olema lõplik tagavara, sest kohalikest konksudest saab mööda minna.

### Andke nimetamisele selged reeglid

Standardige kirjapildi tavad keele kaupa, nõudke kavatsust avavaid nimesid, keelake eksitavad lühendid ja määratlege tavad loogikaväärtustele, kogumitele, ühikutele ja asünkroonsetele toimingutele. Pange oma valdkonna sõnavara kirja ühisesse sõnastikku, et sama mõiste kannaks kõikjal sama nime.

### Juhtige mitmekeelset järjepidevust teadlikult

Mitut keelt hõlmavas koodibaasis püüelge järjepidevate mõistete (veakäsitluse mustrid, logimise struktuur, projekti paigutus) poole isegi seal, kus süntaks erineb. Pakkuge keelepõhised konfiguratsioonid keskhoidlast, et uus teenus pärib standardid mallide või karkassi kaudu automaatselt.

### Kodifitseerige idioomid ja paradigmad

Minge vormindamisest kaugemale. Pange kirja eelistatud idioomid, näiteks kuidas käsitleda vigu, kuidas struktureerida mooduleid ja millal kasutada erandeid või tulemustüüpe, koos paradigmadega, mida teie meeskonnad eelistavad. Seal elab päris loetavus ja hooldatavus.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Range automaatvormindaja, nullkonfiguratsioon | Lõpetab kõik vormindusvaidlused; kohene järjepidevus; triviaalne sisseelamine | Mõned ebameeldivad valikud pole vaidlustatavad; suur algne erinevus esmakordsel rakendamisel |
| Konfigureeritav linter majareeglitega | Kohandatud organisatsiooni vajadustele; saab kodeerida päris vigu ennetavaid reegleid | Konfiguratsiooni triiv; reeglite üle nämmutamine; hoolduskoorem |
| Kogukonna standard tervikuna üle võetud | Uutele töötajatele tuttav; tugev tööriistaökosüsteem; vähene hooldus | Ei pruugi sobida nišipiirangutega; aeg-ajalt kohmakad reeglid |
| Kohandatud sisemine standard | Sobib organisatsiooniga täpselt | Kallis kirjutada ja hooldada; värvatutele võõras; nõrgad tööriistad |
| Meeskonnapõhine autonoomia | Kõrge kohalik moraal; kontekstipõhine | Killustumine; valus meeskondadevaheline liikuvus; ebajärjekindlad tööriistad |

Jõustatud vaikeväärtused vahetavad veidi individuaalset autonoomiat suurte kollektiivsete võitude vastu: vähem ülevaatuse hõõrdumist, kiirem sisseelamine ja usaldusväärne automatiseerimine. Peamine risk on standardi ülekonstrueerimine sadadeks reegliteks, mis aeglustavad kõiki, ennetamata päris defekte. Hoidke reeglistik väike ja tõenditel põhinev ning kalduge olemasoleva standardi ülevõtmise poole, et hooldus püsiks odav.

## Küsimused meeskonnaga arutamiseks

1. **Millised linteri reeglid peaksid ehituse ebaõnnestama ja kuidas ülendada reegel hoiatusest veaks, peatamata kõiki?** See peatükk väidab, et iga reegel vajab jõustamismehhanismi ja uued reeglid peaksid maanduma hoiatusrežiimis, nende järjekord puhastatama ja siis muudetama veaks. Suures meeskonnas blokeerib reegli veaks muutmine räpase koodibaasi vastu üleöö sadu seoseta muudatusi. Tooge koosolekule kõvad tõendid: praegune rikkumiste arv iga kandidaatreegli kohta ja kas see on automaatselt parandatav või vajab inimlikku otsustust. Suurettevõtetes ja riigiasutustes toidab läbimise/läbikukkumise joon ka auditiväravaid, seega nõrgestab mitmetähenduslik reeglistik teie vastavuse lugu. Otsustage etapiviisiline juurutamine: parandage automaatselt, mida saab, eelarvestage puhastus ja seejärel sulgege värav.

2. **Kui esmakordselt rakendate vormindajat oma pärandkoodile, kuidas hoiate ümbervorminduse git blame'i rikkumast ja ülevaatusi uputamast?** Kompromisside tabel hoiatab suure algse erinevuse eest ja antimustrite osa toob esile ümbervorminduse commit'ide segamise loogikamuudatustega. Üks kõikehaarav ümbervormindus kirjutab ümber tuhandeid ridu ja paneb blame'i osutama ümbervormindusele, mitte päris autorile, mis teeb haiget igaühele, kes aastaid hiljem silub. Tehke ümbervormindus ühe eraldatud, selgelt märgistatud commit'ina ja registreerige see blame'i eiramisfailis, et ajalugu jääks kasulikuks. Audiitorite jaoks, kes jälitavad, kes mida muutis, on see eraldatus vahe puhta tõendi ja müra vahel. Leppige järjestus kokku enne koodi puudutamist, mitte pärast.

3. **Kes omab teie nimetamise sõnastikku ja valdkonna sõnavara ning kuidas lisatakse uus termin?** Peatükk nimetab nimetamist suurima hoovaga loetavuse otsuseks ja palub kirjutada valdkonna sõnavara ühisesse sõnastikku. Ilma nimetatud omanikuta saab sama mõiste meeskondades kolm eri nime ning staatiline analüüs ja otsingutööriistad kaotavad usaldusväärsuse. Tooge näiteid mõistetest, millel on teie koodibaasis juba vastuolulised nimed, konkreetse signaalina. Määrake üks omanik ja kerge ettepanekute tee, nii et termini lisamine või ümbernimetamine on väike ülevaadatud muudatus, mitte vaidlus igas tõmbetaotluses. Vastus muudab sisseelamist: uus töötaja loeb ühte sõnastikku, selle asemel et ebajärjekindlast koodist kavatsust pöördprojekteerida.

4. **Kas iga keele jaoks võtate tunnustatud kogukonna või tarnija stiilijuhendi tervikuna ja kus on majasisesed erinevused tegelikult õigustatud?** See peatükk väidab, et peaksite võtma aluseks olemasoleva standardi ja dokumenteerima ainult organisatsioonile vajalikud erinevused, sest kohandatud standard on kallis kirjutada ja värvatutele võõras. Vastassuunaline tõmme on päris: sisemine piirang (turbereegel, pärandraamistik, ligipääsetavuse nõue) läheb vahel kogukonna vaikeväärtusega tõesti vastuollu ja iga hoitav erinevus on reegel, mida te nüüd igavesti omate ja hooldate. Tooge koosolekule kavandatud erinevuste nimekiri, igaühel seda motiveeriv konkreetne piirang, ja olge valmis kärpima iga erinevuse, mis on vaid maitse. Suurettevõtetes ja riigiasutustes tähendab laiema keelekogukonnaga kattuv alus ka seda, et lepinglised ja uued tarnijad saabuvad juba ladusatena, mis lühendab sisseelamist ja tugevdab hooldatavuse tõendeid, mida audiitorid otsivad.

5. **Millised tavad on mitmekeelses koodibaasis tõeliselt universaalsed ja millised jäävad keelekohasteks ning kuidas peatada hoidlapõhiste konfiguratsioonide triiv?** Peatükk palub järjepidevaid mõisteid (veakäsitlus, logimise struktuur, projekti paigutus) keelte vahel isegi seal, kus süntaks erineb, ja keskhoidlast pakutavaid keelepõhiseid konfiguratsioone, et uued teenused päriksid standardid automaatselt. Pinge on, et ühe keele idioomide surumine teisele toodab kohmakat ja mitteidiomaatilist koodi, samas kui igal meeskonnal oma konfiguratsiooni hargneda laskmine lõppeb sellega, et „standard“ ei tähenda midagi. Tooge inventuur praegustest hoidlapõhistest linteri ja vormindaja konfiguratsioonidest ja erinevus, mis näitab, kui kaugele need on juba lahknenud, konkreetse signaalina. Kümneid teenuseid käitavas suures organisatsioonis otsustage levitamismehhanism (mallid, karkass, ühine konfiguratsioonipakett), nii et reeglimuudatus levib korra, mitte ei kopeerita käsitsi igasse hoidlasse.

6. **Millal on reegli keelamine õigustatud, kes vaatab mahasurumise üle ja kuidas hoida üldised keelamised standardit seestpoolt õõnestamast?** Antimustrite osa märgistab laialdased reasisesed mahasurumised märgina, et reegel on vale või meeskond on alla andnud, samas surub jäik eranditeta poliitika inimesi linteri rahuldamiseks halvemat koodi kirjutama. Leppige kokku kerge tee: mahasurumine peab kandma põhjust, asuma kitsaimas võimalikus ulatuses ja olema ülevaatusel nähtav, mitte maetud globaalsesse eiramisfaili. Tooge praegune mahasurumiste arv reegli ja hoidla kaupa, sest sadu kordi maha surutud reegel ütleb teile midagi reegli, mitte koodi kohta. Reguleeritud ja avaliku sektori töös nõrgestavad põhjendamata üldised mahasurumised otse auditi lugu, sest torustik ei suuda enam näidata, et ühendatud kood tegelikult läbis kokkulepitud väravad.

## Sektori vaade

**Idufirma.** Kiirus võidab, seega võtke esimesel päeval oma ühe keele kogukonna vormindaja ja linteri vaikeväärtused ning siduge need commit'i-eelse konksu ja CI-ga enne, kui saabub teine insener. Ärge kirjutage maja stiili, mille hooldamiseks teil pole aega: hoidlas tarnitud konfiguratsioon ongi kogu standard. Teise keele lisamisel haarake selle keele kanoonilise juhendi järele, mitte ärge leiutage tavasid nullist.

**Väikeettevõte.** Kui pole eraldi tööriistade spetsialisti ja eelarve on kitsas, toetuge täielikult tasuta kindla arvamusega vormindajale, mis tuleb keelega kaasa või selle kõrval, ja võtke selle vaikeväärtused, mitte neid häälestades. See on selge osta-mitte-ehita juhtum: kohandatud reeglistiku hooldamine maksab aega, mida teil pole, valmisvormindaja aga ei maksa midagi ja lõpetab stiilivaidluse kohe. Hoidke konfiguratsioon hoidlas, et järgmisel aastal palgatav üks lepinguline pärib selle ilma vestluseta.

**Suurettevõte.** Suures mahus on töö valitsemine paljude meeskondade üle: keskne insenerstandardite hoidla, mis hoiab keelepõhiseid vormindaja ja linteri konfiguratsioone, uued teenused genereeritud neid konfiguratsioone tõmbavatest mallidest ja CI väravad, mis blokeerivad mittevastavad ühendamised. Versioneerige reeglistikku nagu koodi ja suunake muudatused perioodilise ülevaatuse kaudu, et standardid areneksid teadlikult, mitte ei triiviks. Tasu on, et insenerid liiguvad meeskondade vahel tuttavasse koodi ja automaattööriistad annavad usaldusväärse signaali, sest iga hoidla on järjepidev.

**Riigisektor.** Hanked ja vastutus kujundavad valikut: nõudke käitusloa (ATO) nõuete osana konkreetset stiili- ja turbereeglistikku ning laske torustikul auditi tõendina väljastada aruanne, mis näitab, et iga ühendatud muudatus läbis kokkulepitud väravad. Kuna vormindajat rakendatakse automaatselt, näeb mitme tarnija ja lepinglise kood välja järjepidev, mis kaitseb avalikku hooldustööd kaua pärast lepingute lõppu. Eelistage kohandatud reeglitele tunnustatud kogukonna aluseid, et standard oleks läbipaistev ja iga tulevane tarnija saaks selle omaks võtta ilma patenteeritud lukustuseta.

## Näited

**Idufirma.** Neljaliikmeline idufirma võtab esimesel päeval oma ühe keele kogukonna vormindaja ja linteri vaikeväärtused ning seob need commit'i-eelse konksu ja CI-ga, et keegi ei vaidleks ülevaatusel tühikute üle. Kuna konfiguratsioon tarnitakse hoidlas, pärivad viies ja kuues värvatu selle automaatselt ega näe kunagi vormindamise kommentaari. Kui meeskond lisab hiljem teise keele, haaravad nad selle keele standardjuhendi järele, mitte ei leiuta maja stiili, mille hooldamiseks pole aega.

**Suurettevõte.** Suur pank käitab kümnetes meeskondades Java, Pythoni ja TypeScripti teenuseid. Ta avaldab keskse „insenerstandardite“ hoidla, mis hoiab iga keele ühiseid vormindaja ja linteri konfiguratsioone. Uued teenused genereeritakse neid konfiguratsioone tõmbavast mallist, nii et iga hoidla alustab vastavana. CI blokeerib ühendamised iga rikkumise korral ja kvartaalne ülevaatus juhib reeglimuudatusi. Meeskondade vahel liikuvate inseneride sisseelamise aeg langeb märgatavalt, sest iga hoidla näeb tuttav välja.

**Riigisektor.** Pärandsüsteemi moderniseeriv avaliku sektori asutus nõuab käitusloa (ATO), süsteemi tootmises käitamiseks vajaliku ametliku heakskiidu nõuete osana ligipääsetavuse ja turbe linteri reeglistikku. Stiilivastavus saab auditi tõendite osaks: torustik väljastab aruande, mis näitab, et kogu ühendatud kood läbis kokkulepitud [staatilise analüüsi](https://en.wikipedia.org/wiki/Static_program_analysis) väravad. Kuna vormindajat rakendatakse automaatselt, toodavad mitme tarnija lepinglised visuaalselt järjepidevat koodi, mis teeb valitsuse pikaajalise hooldustöö pärast lepingute lõppu lihtsamaks.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Standardite kasutuselevõtu kulu on suuresti ühekordne: juhendite valimine, tööriistade sidumine ja ühe suure algse ümbervorminduse commit'i rakendamine. Korduv kulu on madal, sest jõustamine on automatiseeritud. Standardite *mittekasutuselevõtu* kulu on korduv ja kuhjuv: iga ülevaatus kulutab minuteid stiilile, iga sisseelamine on aeglasem, staatilise analüüsi tööriistad toodavad müra ja ebajärjekindel kood peidab vigu. Suures organisatsioonis liituvad need minutid täistööajaga töötajate kaoks.

Tasuvus ilmneb väiksema ülevaatuse viivituse, vähemate stiiliga seotud ülevaatuskommentaaride, kiirema sisseelamise ja automaattööriistade tugevama signaalina. Reguleeritud keskkondades on lisatasu auditivalmidus: tõendatavad jõustatud kontrollid vähendavad vastavusülevaatuste vaeva ja riski. Juhtkonnale põhjendamiseks raamistage standardid arendajate tootlikkuse ja auditiseisundi odava ja suure hoovaga hoovana ning pange ebajärjekindluse praegusele kulule number ülevaatuskommentaaride analüüsi ja sisseelamisküsitluse andmete abil.

## Antimustrid ja lõksud

- **Stiili üle vaidlemine koodiülevaatusel:** märk, et jõustamine pole automatiseeritud; viige reegel tööriistadesse.
- **Lugemata standardidokument:** jõustamiseta vikileht on dekoratsioon; iga reegel vajab mehhanismi.
- **Reeglite laienemine:** sadu pedantseid reegleid, mis aeglustavad tööd, ennetamata defekte.
- **Konfiguratsiooni triiv:** iga hoidla hargneb oma linteri konfiguratsiooni, kuni „standard“ ei tähenda midagi.
- **Kogu hoidla vormindamine funktsioonitöö keskel:** ümbervorminduse commit'ide segamine loogikamuudatustega hävitab ülevaatuse ja blame'i; tehke suured ümbervormindused eraldatud, selgelt märgistatud commit'ides.
- **Linteri eiramine üldiste mahasurumistega:** laialdased reasisesed keelamised annavad märku valest reeglist või alla andnud meeskonnast.
- **Standardid ilma omanikuta:** selge omaniku puudumine tähendab, et reeglid ei arene kunagi ja mädanevad.

## Küpsusmudel

- **Tase 1, algatamine:** stiil on autoripõhine ja reaktiivne; ühiseid konfiguratsioone pole; vormindamise üle vaieldakse ülevaatusel ja selle lahendab see, kes sel päeval kõige rohkem hoolib.
- **Tase 2, arendamine:** üksikud meeskonnad võtavad kasutusele vormindaja ja linteri, kuid konfiguratsioonid ja reeglistikud erinevad meeskonniti ja hoidlati, nii et järjepidevus peatub iga meeskonna piiril.
- **Tase 3, standardimine:** keelepõhised kesksed ühised konfiguratsioonid on dokumenteeritud ja jõustatud kogu organisatsioonis; CI blokeerib mittevastavad ühendamised; uued hoidlad pärivad standardid mallide või karkassi kaudu automaatselt.
- **Tase 4, juhtimine:** standardit mõõdetakse ja juhitakse andmetega: rikkumiste määr, mahasurumiste arv, stiiliga seotud ülevaatuskommentaarid ja sisseelamise aeg jälgitakse lähtetaseme suhtes ning reeglimuudatused ülendatakse või lõpetatakse selle tõendi, mitte arvamuse põhjal.
- **Tase 5, orkestreerimine:** standardeid täiustatakse pidevalt ja need on lõimitud kogu organisatsioonis; mitmekeelsed idioomid ja valdkonna sõnavara on dokumenteeritud ja jõustatud, jõustamine on peaaegu hõõrdumiseta ning reeglistik kohaneb keelte, tööriistade ja organisatsiooni vajaduste muutudes.

## Arutelumõtted

- Kus on piir jõustatud reegli ja inseneri otsustust usaldava dokumenteeritud suunise vahel?
- Kuidas peaks organisatsioon käsitlema armastatud kogukonna reeglit, mis läheb vastuollu päris sisemise piiranguga?
- Kes omab standardeid ning kuidas reeglimuudatusi kavandatakse, arutatakse ja juurutatakse häireta?
- Millised tavad peaksid mitmekeelses koodibaasis olema tõeliselt universaalsed ja millised jääma keelekohasteks?
- Kuidas lisada standardid tagantjärele suurele pärandkoodibaasile ilma häiriva suure paugu ümbervorminduseta?
- Millist rolli peaksid mängima tehisaru abil töötavad tööriistad idioomide soovitamisel või jõustamisel mehaanilisest vormindamisest kaugemal?

## Põhijäreldused

- Käsitlege stiili automatiseeritud ja lahendatud probleemina, et inimesed vaataksid üle kujundust ja korrektsust.
- Võtke üle olemasolevad kogukonna standardid ja dokumenteerige ainult erinevused.
- Jõustage redaktori, commit'i-eelse konksu ja CI kihtides, kus CI on autoriteetne värav.
- Hoidke reeglistik väike, kaitstav ja keskselt juhitud.
- Loetavus võidetakse tõeliselt nimetamises ja idioomides, mitte tühikutes.

## Viited ja lisalugemine

- Robert C. Martin, *Clean Code: A Handbook of Agile Software Craftsmanship*
- Andrew Hunt ja David Thomas, *The Pragmatic Programmer*
- Steve McConnell, *Code Complete*
- Dustin Boswell ja Trevor Foucher, *The Art of Readable Code*
- Kevlin Henney (toim), *97 Things Every Programmer Should Know*
- Google, *Google Engineering Practices* ja keelte stiilijuhendid (viitenäidetena)
