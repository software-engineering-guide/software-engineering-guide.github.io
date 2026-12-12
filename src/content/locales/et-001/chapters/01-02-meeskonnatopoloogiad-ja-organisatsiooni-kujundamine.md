# 1.2 Meeskonnatopoloogiad ja organisatsiooni kujundamine

## Ülevaade ja motivatsioon

See, kuidas te inimesed meeskondadeks jagate, määrab, millist tarkvara te suudate ehitada ja kui kiiresti. See pole metafoor. See on peaaegu mehaaniline tagajärg, mida tuntakse [Conway seadusena](https://en.wikipedia.org/wiki/Conway%27s_law): organisatsioonid kavandavad süsteeme, mis peegeldavad nende endi suhtlusstruktuure. Kui kolm meeskonda ehitavad [kompilaatorit](https://en.wikipedia.org/wiki/Compiler), saate kolmeläbilise kompilaatori. Kui teie makseloogika on jaotatud eessüsteemi, taustasüsteemi ja andmebaasimeeskonna vahel, vajab iga maksemuudatus kolmepoolset koordineerimist. Väikeses organisatsioonis on see hallatav. Suures muutub organisatsiooniskeemi kuju peamiseks piiranguks teie inseneritööle, arhitektuurile, tarnekiirusele ja kvaliteedile. Seega on meeskonnastruktuuri kujundamine täisväärtuslik insenertegevus, mitte personaliosakonna järelmõte.

Meeskonnatopoloogiad annavad selleks kujundamiseks teadliku sõnavara. Selle asemel et lasta struktuuril juhuslikult ümberkorralduste ja koosseisu kaudu kuhjuda, valivad küpsed organisatsioonid meeskonnatüübid ja suhtlusviisid teadlikult ning vaatavad need valikud süsteemi ja äri arenedes üle. Eesmärk on hoida iga meeskonna [kognitiivne koormus](https://en.wikipedia.org/wiki/Cognitive_load), see kogumaht, mida meeskond peab tulemuslikuks tööks peas hoidma, madal, nii et meeskonnad saaksid oma valdkonda algusest lõpuni omada ja pakkuda püsivat väärtusvoogu ilma teisi pidevalt ootamata.

Suurettevõtetele ja riigiasutustele on see distsipliin määrav. Suured organisatsioonid kipuvad loomulikult paisuma sügavateks hierarhiateks, pikkade järjekordadega jagatud teenusteks ja üleandmisahelateks, mis muudavad kahepäevase muudatuse kahekuuliseks projektiks. Riigisektoris lisanduvad hankepiirid, lepinguliste meeskonnad ja kohustuslik [ülesannete lahusus](https://en.wikipedia.org/wiki/Separation_of_duties), mis killustavad omandit veelgi. Teadliku topoloogia kujundamisega võidavad sellised organisatsioonid voo tagasi: nad joondavad meeskonnad väärtusvoogudega, ehitavad kognitiivset koormust vähendavaid platvorme ja valivad suhtlusmustrid, mis muudavad sõltuvused nähtavaks ja sihilikuks, mitte varjatuks ja püsivaks.

## Põhiprintsiibid

- Conway seadusest ei pääse; kujundage meeskonnad nii, et need vastaksid soovitud tarkvaratehnikale („pööratud manööver“).
- Optimeerige meeskonna kognitiivset koormust, mitte üksikisikute maksimaalset hõivatust.
- Eelistage vooga joondatud meeskondi, kes omavad väärtuse lõiku algusest lõpuni.
- Platvormid on olemas selleks, et vähendada vooga joondatud meeskondade kognitiivset koormust, mitte väravavalvuriks olemiseks.
- Muutke meeskondadevaheline suhtlus sõnaselgeks ja piiratuks: koostöö, X-teenusena või hõlbustamine.
- Minimeerige sõltuvusi; iga meeskondadevaheline üleandmine on järjekord ja risk.
- Meeskonnastruktuur on elav kavand, mis peab arenema koos süsteemi ja äriga.

## Soovitused

### Kasutage nelja põhilist meeskonnatüüpi

Meeskonnatopoloogiad määratlevad neli meeskonnatüüpi, mis katavad enamiku vajadusi. Vooga joondatud meeskonnad on vaikevalik: igaüks omab kindla toote, teenuse või kasutajateekonna pidevat töövoogu algusest lõpuni. Platvormimeeskonnad pakuvad sisetooteid (arvutusressurss, juurutus, andmetorustikud, identiteet), mida vooga joondatud meeskonnad tarbivad iseteenindusena, mis vähendab nende kognitiivset koormust. Võimestavad meeskonnad on spetsialistid (testimine, turve, jälgitavus), kes juhendavad vooga joondatud meeskondi võimekust üles ehitama ja astuvad seejärel kõrvale. Keerukate alamsüsteemide meeskonnad omavad komponente, mis nõuavad sügavat erialateadmist (hinnakujunduse mootor, [videokoodek](https://en.wikipedia.org/wiki/Video_codec), krüptomoodul), mille puhul poleks mõtet, et iga meeskond seda teadmist kannaks. Enamik teie meeskondi peaks olema vooga joondatud; ülejäänud kolm tüüpi on nende toetamiseks.

### Rakendage pööratud Conway manöövrit

Kuna tarkvara peegeldab organisatsiooni struktuuri, kujundage meeskonnad nii, et need tooksid soovitud tarkvara. Tahate selgete piiridega lõdvalt seotud teenuseid? Looge selgete omandipiiridega lõdvalt seotud meeskonnad. Tahate maksevõimekust, mis tarnib oma graafikus? Moodustage maksemeeskond, mis omab seda esiotsast taguotsani. Ärge võidelge Conway seadusega kangelasliku koordineerimisega. Joonistage meeskondade piirid ümber, et soovitud arhitektuur muutuks väikseima takistuse teeks.

### Juhtige kognitiivset koormust teadlikult

Meeskond suudab hallata vaid teatud hulka. Kognitiivne koormus hõlmab valdkonna keerukust, tehnoloogiaid, käituskoormust ja huvipoolte laiust. Kui meeskond omab liiga palju omavahel seostumata teenuseid, kukuvad nii kvaliteet kui ka kiirus. Seega piirake iga meeskonna vastutus valdkonnaga, mida ta suudab päriselt omandada, ning kasutage platvorme ja võimestavaid meeskondi, et võtta temalt ebaoriginaalne keerukus. Hoidke meeskonnad ligikaudu viie kuni üheksa liikmega: piisavalt väikesed, et hõlpsasti suhelda ja nii-öelda paari pitsaga kõhud täis saada.

### Valige suhtlusviisid teadlikult

Piirake meeskondadevaheline suhtlus kolme viisiga. Koostöö on kahe meeskonna tihe ja suure ribalaiusega töö kindla aja jooksul; see on avastamiseks võimas, kuid kallis, seega hoidke see ajutisena. X-teenusena on puhas pakkuja ja tarbija suhe hästi määratletud liidesega, ideaalne platvormi tarbimiseks suures mahus. Hõlbustamine tähendab, et üks meeskond aitab teisel õppida, mida teevad võimestavad meeskonnad. Nimetage iga olulise meeskondadevahelise suhte viis ja käsitlege sama kahe meeskonna pikalt kestvat koostööd märgina, et nende piir on vales kohas.

### Valige läbivate funktsioonide tegevusmudel

Turvet, andmeid, disaini ja sarnaseid distsipliine saab korraldada kolmel viisil: tsentraliseeritult (üks meeskond omab seda kõigi jaoks), födereeritult (spetsialistid on osalise ajaga lõimitud ja koordineerivad gildi kaudu) või lõimitult (igas vooga joondatud meeskonnas pühendunud spetsialist). Tsentraliseeritus annab järjepidevuse ja sügavuse, kuid muutub pudelikaelaks. Lõimitus annab kiiruse ja konteksti, kuid ähvardab ebajärjepidevuse ja dubleerimisega. Födereeritus (sageli keskus-ja-kodarad või [praktikakogukonna](https://en.wikipedia.org/wiki/Community_of_practice) mudel) asub nende vahel. Valige iga funktsiooni ja mastaabi kohta eraldi. Enamik suuri organisatsioone jõuab nende distsipliinide puhul födereeritud mudelini, kus väike keskne tuum kehtestab standardid.

### Investeerige InnerSource'i

[InnerSource](https://en.wikipedia.org/wiki/Inner_source) toob [avatud lähtekoodiga](https://en.wikipedia.org/wiki/Open-source_software) koostöömustrid organisatsiooni sisse: jagatud sisemised hoidlad, avaldatud panustamisjuhised, [koodiülevaatus](https://en.wikipedia.org/wiki/Code_review) üle meeskonnapiiride ja selged hooldajad. Kui meeskond vajab muudatust teise meeskonna komponendis, saab ta selle ise panustada, selle asemel et esitada pilet ja oodata järjekorras. See leevendab meeskondadevahelisi sõltuvusi omandit lahustamata ning levitab suures inseneride kogukonnas teadmisi ja standardeid loomulikul teel.

## Kompromissid: plussid ja miinused

| Läbivate funktsioonide mudel | Plussid | Miinused |
| --- | --- | --- |
| Tsentraliseeritud (üks meeskond kõigile) | Järjepidevus, sügav oskusteave, selged standardid | Pudelikael, järjekorrad, tootekonteksti kadu |
| Födereeritud (keskus ja kodarad, gildid) | Tasakaalustab järjepidevust ja kiirust; jagab teadmisi | Nõuab koordineerimisdistsipliini; vastutus võib hägustuda |
| Lõimitud (spetsialist igas meeskonnas) | Kiire, kontekstirikas, tugev omanikutunne | Dubleerimine, ebajärjepidevus, suures mahus raske mehitada |

| Meeskonnatüüp | Sobib kõige paremini | Ülekasutuse risk |
| --- | --- | --- |
| Vooga joondatud | Enamik toote- ja teenusetarnet | Puudub; see peaks domineerima |
| Platvorm | Ühise kognitiivse koormuse vähendamine | Muutub elevandiluutorni väravavalvuriks |
| Võimestav | Võimekuse ajutine levitamine | Muutub püsivaks sõltuvuseks |
| Keeruka alamsüsteemi | Tõeliselt sügavad erialavaldkonnad | Kasutatakse ettekäändena tavalise töö endale hoidmiseks |

Korduv kompromiss on autonoomia ja järjepidevuse vahel. Täiesti autonoomsed meeskonnad liiguvad kiiresti, kuid hakkavad standardites, tööriistades ja turbehoiakus lahku triivima. Täiesti tsentraliseeritud kontroll hoiab asjad järjepidevad, kuid lämmatab voo. Hea topoloogia leiab õmbluskoha: autonoomia vooga joondatud tarne jaoks, pluss õhukesed kesksed standardid ja sillutatud teega platvormid (hästi toetatud vaiketööriistad, mis muudavad nõuetele vastava valiku lihtsaks) asjade jaoks, mis tõesti peavad olema järjepidevad.

## Küsimused meeskonnaga arutamiseks

1. **Millised konkreetsed märgid näitavad, et meeskonna kognitiivne koormus on liiga suur, enne kui kvaliteet kokku kukub?** „Piira iga meeskond valdkonnaga, mida ta suudab omandada“ on kerge öelda ja ilma tõenditeta raske teostada, sest kognitiivne koormus püsib nähtamatu, kuni tarne ja töökindlus halvenevad. Jälgige mõõdetavaid sümptomeid: seostumata teenuste või hoidlate arv meeskonna kohta, sisseelamise kestus, valdkondade arv, mille vahel üks insener peab nädalas konteksti vahetama, ning kasvav intsidentide määr meeskonna vastutusala nurkades. Suurele organisatsioonile on see oluline, sest ülekoormatud meeskonnad muutuvad vaikselt pudelikaelteks, mida ükski ümberkorralduse skeem ei ennusta. Tooge arutelule need numbrid ja meeskonna enda tunnetus, mida nad suudavad peas hoida ja mida mitte. Kui signaalid näitavad ülekoormust, on käiguks eraldada ebaoriginaalne töö platvormile või võimestavale meeskonnale, mitte nõuda rohkem kangelastegusid.

2. **Kas ümberkorraldus on siin tõesti häiringut väärt või toidate ümberkorraldussõltuvust?** Piiride ümberjoonistamine pööratud Conway manöövri rakendamiseks on võimas, kuid iga ümberkorraldus hävitab ka stabiilsuse, mida meeskonnad kokkukasvamiseks vajavad, ja nullib vaevaga omandatud valdkonnateadmised. Kaalul on praeguse struktuuri püsiv koordineerimismaks selle muutmise ühekordse kulu ja moraalilöögi vastu. Suurettevõtetes ja riigiasutustes muudavad hankepiirid, lepinguliste meeskonnad ja kohustuslik ülesannete lahusus ümberkorraldused aeglasemaks ja kallimaks, seega peaks lävend olema kõrgem. Tooge tõendeid sõltuvustest tingitud viivituse kohta: mitu algatust seisab teise meeskonna järel ja kui kaua. Korraldage ümber, kui see ootamine on struktuurne ja suur, ning hoiduge segamisest, kui valu on ajutine või odavam lahendada InnerSource'i panustega ja selgemate liidestega.

3. **Milline sündmus paneb teid turbe, andmete ja disaini puhul liikuma lõimitud, födereeritud ja tsentraliseeritud mudeli vahel?** Peatüki soovitus on valida iga funktsiooni ja mastaabi kohta eraldi ning raskem distsipliin on ette otsustada, milline kasv või risk paneb teid selle valiku üle vaatama. Viiekümne inseneri juures sobiv mudel võib viiesaja juures muutuda pudelikaelaks või järjepidevuse katastroofiks, ning eriti suurettevõtted ja riigiasutused peavad nimetama standardid, mida väike keskne tuum alati hoiab. Tooge iga funktsiooni praegused ooteajad ja järjepidevuse lüngad: mitme nädalaste ülevaatusjärjekordadega keskne turvameeskond on märk födereerimiseks, samas kui kokkusobimatuid andmemudeleid tootvad lõimitud spetsialistid on märk keskse standardituuma lisamiseks. Otsustage päästik kohe, näiteks järjekorra pikkuse lävi või auditi leid, et muutus oleks kavandatud areng, mitte kriisireaktsioon. Vastus määrab, kas investeerite sillutatud teedesse ja eestvedajatesse või kesksesse keskusesse.

4. **Kuidas te teate, kas platvormimeeskond tõesti vähendab kognitiivset koormust või muutub vaikselt väravavalvuriks?** Platvorm on selleks, et muuta nõuetele vastav ja töökindel valik iseteeninduse kaudu lihtsaks, ning seesama meeskond võib triivida tööriistade kohustuslikuks muutmisse, iga taotluse käsitsi ülevaatamisse ja just selle hõõrdumise lisamisse, mida ta pidi eemaldama. Suurele organisatsioonile otsustab see erinevus, kas platvormiinvesteering tasub end ära või muutub keskseks pudelikaelaks, mille taga kõik vooga joondatud meeskonnad järjekorras seisavad. Kaalul on ühelt poolt järjepidevus ja kontroll, teiselt tarbija autonoomia ja voog. Tooge tõendeid, mida tarbija ära tunneks: kui kaua võtab vooga joondatud meeskonnal piletita iseteenindusena uue keskkonna või torustiku saamine, iseteeninduslike ja inimese vahendatud toimingute suhe ning platvormi kasutuselevõtt, mõõdetuna meeskondade järgi, kes valivad selle, mitte nende järgi, kes on sinna sunnitud. Suurettevõtetes ja riigiasutustes nõudke, et platvorm toodaks auditi ja vastavuse tõendid automaatselt, mitte käsitsi väravate kaudu, sest platvorm, mis täidab ülesannete lahususe nõuet inimülevaataja lisamisega, on loonud uuesti just selle pudelikaela, mille lahustamiseks teda rahastati.

5. **Millised teie meeskondadevahelised suhted on jäänud püsivaks koostööks ja mis muudaks igaühe neist puhtaks teenuseliideseks või ümber joonistatud piiriks?** Koostööviis peaks olema intensiivne ja ajutine ning lõputu paar on tavaliselt märk, et omand on vales kohas või et kahe meeskonna vahelist liidest pole kunagi sõnaselgeks tehtud. Suures mahus on see oluline, sest nimetamata püsiv koostöö on koht, kuhu koordineerimiskulu peitub: seda pole ühelgi organisatsiooniskeemil, kuid see maksustab iga muudatust, mida kaks meeskonda puudutavad. Kaalul on lähedal püsimise avastusväärtus voo vastu, mille saate, kui muudate suhte määratletud liidesega X-teenusena lepinguks või liidate vastutuse üheks meeskonnaks. Tooge nimekiri meeskonnapaaridest, kes on koostööd teinud järjest üle kvartali, muudatused, mis viimastel kuudel nõudsid mõlemat meeskonda, ja kas nende vahele saaks kirjutada stabiilse liidese. Suurettevõtetes ja riigiasutustes, kus lepinguliste piirid ja hankeosad võivad üleandmise aastateks külmutada, nimetage, milliseid suhteid saate muuta liidese ja InnerSource'i panustega ning millised on lepinguliselt fikseeritud ja tuleb juhtida sõnaselgete sõltuvustena.

6. **Kui võimestav meeskond aitab teisel meeskonnal võimekust ehitada, kuidas te teate, et see õnnestus ja saab kõrvale astuda, mitte muutuda püsivaks sõltuvuseks?** Võimestavad meeskonnad peaksid juhendama vooga joondatud meeskonda testimist, turvet või jälgitavust valdama ja seejärel edasi liikuma ning ilma selge väljumistingimuseta kivistub juhendamissuhe püsiteenuseks, mida vooga joondatud meeskond tegelikult kunagi ei omanda. Suure organisatsiooni jaoks on see vahe võimekuse levitamisel kümnetesse meeskondadesse ja igal aastal halvemini skaleeruva uue jagatud pudelikaela loomisel. Kaalul on spetsialistimeeskonna pakutav sügavus ja järjepidevus autonoomia ning algusest lõpuni omandi vastu, mida püüate vooga joondatud meeskondades üles ehitada. Tooge tõendeid oskuste ülekandumise kohta: kas vastuvõttev meeskond saab tööga nüüd ilma võimestava meeskonnata hakkama, mitme meeskonnaga on kindel võimestav rühm korraga seotud ja kui kaua on iga kaasamine kestnud üle kavandatud üleandmise. Suurettevõtetes ja riigiasutustes, kus napp erioskus võib istuda ühe keskse meeskonna või lepingu taga, otsustage ette, kuidas rahastate oskuste ülekandmist ja eestvedajaid, et teadmised hajuksid tarnemeeskondadesse, mitte ei jääks lukku järjekorra taha, mille ees iga audit ja väljalase peab ootama.

## Sektori vaade

**Idufirma.** Käputäie inseneride ja napi rahavaru puhul on õige topoloogia üks vooga joondatud meeskond, mis omab kogu toodet, ning distsipliin seisneb silode loomisest keeldumises enne, kui neid vaja on. Hoiduge palkamast üksikut „DevOps“-i või „QA“ inimest, kellest saab värav; põimige need oskused ühe meeskonna sisse. Hoidke Conway seadus enda kasuks tööle, hoides organisatsiooni lame, nii et arhitektuur püsiks sama lihtne ja muudetav kui meeskond.

**Väikeettevõte.** Eraldi platvormi- ega võimestavat meeskonda te ei mehita, seega ostke platvorm: kasutage hallatavaid pilveteenuseid, majutatud torustikke ja valmis turbetööriistu, et võtta oma ühelt või kahelt meeskonnalt ebaoriginaalne kognitiivne koormus. Käsitlege läbivaid teemasid nagu turve ja andmed kui asju, mida konfigureerite ja tarbite, mitte funktsiooni, mida ise ehitate. Jätke eritellimuslik omand ainult selle ühe keeruka alamsüsteemi jaoks, mis teid tõeliselt eristab, ja laske tarnijatel kanda ülejäänu.

**Suurettevõte.** Suures mahus on probleemiks koordineerimiskulu paljude meeskondade vahel, seega muutke topoloogia sõnaselgeks ja juhitud kavandiks: nelja meeskonnatüübi ühine taksonoomia, nimetatud suhtlusviisid, sillutatud teega platvorm ja InnerSource meeskondadevaheliste järjekordade leevendamiseks. Jälgige sõltuvustest tingitud viivitust ja meeskondade kognitiivset koormust portfellimõõdikutena ning viige ümberkorraldusi läbi teadlike arengutena kõrge lävendiga, mitte iga-aastase refleksina. Õhuke keskne tuum hoiab standardeid, mis peavad olema ühtsed, samas kui vooga joondatud meeskonnad säilitavad tarnes autonoomia.

**Riigisektor.** Hankereeglid, lepinguliste piirid ja kohustuslik ülesannete lahusus killustavad omandit, seega kujundage topoloogia nii, et neid piiranguid täidetaks tööriistade ja selgete liideste, mitte inimeste üleandmiste kaudu. Eelistage födereeritud mudeleid väikese standardituumaga ja platvormi, mis toodab auditi ja vastavuse tõendid automaatselt, nii et ülesannete lahusust jõustavad torustikud, mitte ülevaatusjärjekorrad. Dokumenteerige meeskondade piirid, suhtlusviisid ja tegevusmudel avalikult, et struktuur oleks läbipaistev audiitoritele, järelevalveorganitele ja seda rahastavale avalikkusele.

## Näited

**Idufirma.** Kümne inimesega idufirmas on üks vooga joondatud meeskond, mis omab kogu toodet algusest lõpuni, mis on selles mahus täpselt õige: pole üleandmisi, pole koordineerimismaksu, kõigil on sama kontekst. Häda algab, kui palgatakse eraldi „DevOps-inimene“ ja eraldi „QA-inimene“ ja luuakse kogemata uuesti funktsionaalsed silod, nii et iga väljalase ootab nüüd kahe inimese järel. Nad parandavad kurssi, käsitledes neid palgatuid ühe meeskonna sisse lõimitud platvormi- ja testimisvõimekusena, mitte väravatena, millest töö peab läbi minema. Selles suuruses on odavaim topoloogia see, mis hoiab kõiki ühes voos.

**Suurettevõte.** Suure jaemüüja kassa muutmine oli aeglane, sest eessüsteemi, taustasüsteemi ja täitmise loogika oli jaotatud kolme funktsionaalse meeskonna vahel, mis sundis iga muudatust läbima kolm tööde järjekorda. Pööratud Conway manöövrit rakendades korraldati nad ümber vooga joondatud meeskondadeks kliendi teekondade ümber („sirvimine“, „ostukorv ja kassa“, „ostujärgne“), millest igaüks omas oma lõiku esiotsast taguotsani, toetatuna platvormimeeskonnast, mis pakkus juurutust ja jälgitavust teenusena. Kassamuudatused, mis varem võtsid kvartali, hakkasid jõudma tootmisse päevadega, sest varem meeskondi läbinud koordineerimine toimus nüüd ühe sees.

**Riigisektor.** Riiklik maksuamet pidas keskset turvameeskonda, mis vaatas üle iga väljalaske, tekitades mitmenädalase järjekorra, mis lükkas edasi kriitilisi parandusi. Nad liikusid födereeritud mudelile: väike keskne turvafunktsioon kehtestas standardid ja pakkus eelnevalt kinnitatud, automaatselt skannitud torustike „sillutatud teed“, samas kui iga tarnemeeskonda osalise ajaga lõimitud turbeeestvedajad käsitlesid igapäevaseid otsuseid. Platvorm tootis vastavuse tõendid automaatselt. Kohustuslikud ülesannete lahususe nõuded täideti endiselt, kuid tööriistade ja selgete liideste, mitte inimpudelikaela kaudu, mis lühendas väljalaske läbimisaega drastiliselt ja parandas auditivalmidust.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Halva meeskonnakujunduse eest maksate koordineerimise üldkuluga ja see üldkulu kasvab kiiremini kui lineaarselt meeskondade arvuga, mis peavad tüüpilise muudatuse jaoks sünkroonima. Iga üleandmine on ooteajaga järjekord, teavet kaotav konteksti edastus ja uus võimalus mööda rääkida. Kui rutiinne muudatus vajab kolme meeskonna teekaartide joondamist, pole päris kulu nende töö summa, vaid palju suurem ajakava koostamise, ootamise ja ümbertegemise kulu. Joonistage piirid ümber, et enamik muudatusi mahuks ühe meeskonna omandisse, ja see üldkulu lihtsalt kaob.

Kasutuselevõtu kulu on päris. Ümberkorraldused häirivad ning platvormide ja InnerSource'i tavade ehitamine nõuab eelinvesteeringut enne, kui tasu saabub. Kuid kasutuselevõtmata jätmise kulu kasvab. Organisatsioonid, mis lasevad struktuuril juhuslikult kuhjuda, kuhjavad üleandmisahelaid, kvartalipikkuste järjekordadega jagatud pudelikaelameeskondi ja organisatsiooniskeemi kivistatud arhitektuure. Juhtkonnale põhjendamiseks mõõtke sõltuvustest tingitud viivitust: mitu aktiivset algatust seisab teise meeskonna järel ja kui kaua. Platvormi ja topoloogia investeeringud tasuvad end tavaliselt ära, muutes selle ootamise vooks, mis avaldub lühemates läbimisaegades ja suuremas läbilaskes ilma inimesi lisamata.

## Antimustrid ja lõksud

- Conway seaduse eiramine: arhitektuuri kavandamine, mida organisatsiooni struktuur ei suuda tarnida.
- Funktsionaalsed silod: eraldi eessüsteemi-, taustasüsteemi-, QA- ja käitusmeeskonnad, mis peavad iga muudatuse jaoks koordineerima.
- Jagatud teenuste pudelikael: keskne meeskond, mille taga iga projekt peab järjekorras seisma.
- Platvorm väravavalvurina: platvormimeeskond, mis kohustab, mitte ei teeni, lisades hõõrdumist selle eemaldamise asemel.
- Kognitiivne ülekoormus: meeskonnad omavad laialivalguvaid, seostumata süsteeme, mida nad omandada ei suuda.
- Püsiv „koostöö“: kaks meeskonda on lakkamatult läbi põimunud, mis viitab valesti paigutatud piirile.
- Ümberkorraldussõltuvus: pidev ümberpaigutamine, mis hävitab stabiilsuse, mida meeskonnad kokkukasvamiseks vajavad.

## Küpsusmudel

- **Tase 1, algatamine.** Meeskonnad tekivad juhuse, koosseisu või pärandhierarhia järgi; keegi ei nimeta meeskonnatüüpe ega suhtlusviise; funktsionaalsed silod ja jagatud teenuste pudelikaelad on kõikjal ning sõltuvused jäävad varjatuks, kuni blokeerivad väljalaske.
- **Tase 2, arendamine.** On mõned vooga joondatud meeskonnad ja ilmub esimene platvormi või InnerSource'i katse, kuid mustrit rakendatakse ebaühtlaselt: mõned meeskonnad omavad oma lõiku algusest lõpuni, teised seisavad endiselt kesksete funktsioonide taga järjekorras, ning kognitiivsest koormusest räägitakse anekdootlikult, mitte ei juhita seda.
- **Tase 3, standardimine.** Neli meeskonnatüüpi ja kolm suhtlusviisi on dokumenteeritud ja kasutusel teadlikult kogu organisatsioonis; platvormid ja InnerSource leevendavad meeskondadevahelisi sõltuvusi; turbe, andmete ja disaini tegevusmudel on valitud ja kirja pandud ning uusi meeskondi moodustatakse nende standardite, mitte improvisatsiooni järgi.
- **Tase 4, juhtimine.** Topoloogiat mõõdetakse ja juhitakse lähtetaseme suhtes: meeskonnad jälgivad kognitiivset koormust, sõltuvustest tingitud viivitust (teise meeskonna taga seisvad algatused ja kui kaua), platvormi iseteeninduse suhtarve ja kasutuselevõttu, suhtlusviiside kestust ning tarnevoo mõõdikuid nagu läbimisaeg ja muutmissagedus. Lävendid käivitavad tegevuse, näiteks järjekorra pikkus, mis sunnib funktsiooni födereerima, või püsiv koostöö, mis märgib valesti paigutatud piiri, nii et otsused toetuvad tõenditele, mitte arvamusele.
- **Tase 5, orkestreerimine.** Meeskonnakujundust täiustatakse pidevalt ja see on lõimitud arhitektuuri, toote ja riski planeerimisega; organisatsioon kujundab piire ümber süsteemi ja äri arenedes, lõpetab võimestavad kaasamised, kui oskus on üle kandunud, ja tasakaalustab platvormiinvesteeringuid koormuse nihkudes, hoides kiiret voogu kohanduva püsiomadusena, mitte ühekordse ümberkorraldusena.

## Arutelumõtted

- Mitu meeskonda peab tüüpilise muudatuse puhul koordineerima ja miks?
- Millised meie meeskonnad kannavad liiga suurt kognitiivset koormust ja mida saaks platvorm maha võtta?
- Kus me võitleme Conway seadusega, selle asemel et piire ümber joonistada?
- Kas meie platvormimeeskonnad teenivad vooga joondatud meeskondi või valvavad neid?
- Kas turve, andmed ja disain peaksid meil praegu olema tsentraliseeritud, födereeritud või lõimitud?
- Millised „ajutised“ koostööd on vaikselt muutunud püsivateks sõltuvusteks?

## Põhijäreldused

- Organisatsiooni struktuur määrab arhitektuuri ja tarnekiiruse; kujundage seda teadlikult.
- Kasutage nelja meeskonnatüüpi, vooga joondatud vaikevalikuna ja ülejäänud toeks.
- Rakendage pööratud Conway manöövrit, et soovitud arhitektuur oleks lihtne tee.
- Juhtige kognitiivset koormust; piirake iga meeskond valdkonnaga, mida ta suudab omandada.
- Piirake ja nimetage meeskondadevahelised suhtlusviisid; käsitlege venivaid sõltuvusi piiri defektidena.
- Valige läbivate funktsioonide jaoks mastaabi järgi tsentraliseeritud, födereeritud või lõimitud mudel ning kasutage järjekordade leevendamiseks InnerSource'i.

## Viited ja lisalugemine

- Matthew Skelton ja Manuel Pais, „Team Topologies: Organising Business and Technology Teams for Fast Flow“
- Melvin Conway, „How Do Committees Invent?“ (Conway seaduse algallikas)
- Nicole Forsgren, Jez Humble, Gene Kim, „Accelerate“
- Will Larson, „An Elegant Puzzle: Systems of Engineering Management“
- Sam Newman, „Building Microservices“ (teenuste joondamisest meeskondadega)
- Danese Cooper ja Klaas-Jan Stol, „Adopting InnerSource“, ning InnerSource Commonsi mustrid
- Frederick Brooks, „The Mythical Man-Month“ (suhtluse üldkulu)
