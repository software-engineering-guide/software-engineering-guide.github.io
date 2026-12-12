# 3.10 Sardsüsteemid ja reaalajasüsteemid

## Ülevaade ja motivatsioon

[Sardsüsteem](https://en.wikipedia.org/wiki/Embedded_system) on tarkvara, mis töötab seadmel, mitte üldotstarbelisel arvutil. See elab auto, südamestimulaatori, termostaadi, tehaserobotti või juhtimisseadme sees. Tarkvara on pühendatud sellele seadmele ja seadmel on tavaliselt kitsad piirid mälule, töötlusvõimsusele ja energiale. Te ei saa alati lisaressursse lisada pilvekonsoolis nuppu klõpsates. See, mille tarnite, on sageli see, mis töötab aastaid.

[Reaalajasüsteem](https://en.wikipedia.org/wiki/Real-time_computing) on süsteem, kus korrektsus sõltub ajastusest, mitte ainult õige vastuse andmisest. Turvapadja kontroller, mis arvutab täiusliku avanemiskäsu sekundi võrra hiljem, on täielikult ebaõnnestunud. Reaalajatöö lisab igale ülesandele raske küsimuse: kas see lõpeb oma tähtajaks, iga kord, halvimal juhul? See on teistsugune distsipliin kui veebi- ja pilvetarkvara läbilaskevõime-keskne mõtlemine.

Suurele organisatsioonile loeb see rohkem, kui esmapilgul paistab. Ettevõtted ehitavad ühendatud autosid, meditsiiniseadmeid, tööstuskontrollereid ja miljardeid [asjade interneti](https://en.wikipedia.org/wiki/Internet_of_things) (IoT) seadmeid. Riigid käitavad kaitseplatvorme, lennuelektroonikat, elektrivõrgu kontrollereid ja meditsiinireguleerijaid. Nendes valdkondades võib tarkvaradefekt inimesi vigastada, tootmisliini seisata või riigi julgeolekut ohustada. Reeglid on siin rangemad, testimine raskem ja standardid õiguslikult siduvad. See peatükk aitab teil ehitada tarkvara, mis on päris piirangute all korrektne, õigeaegne, ohutu ja turvaline. See seondub tarkvara konstrueerimisega (peatükk 2.9), hajussüsteemidega (peatükk 3.3), skaleeritavuse ja jõudlusega (peatükk 3.5), taristu ja pilve turbega (peatükk 4.3) ning tarkvara hooldusega (peatükk 3.7).

## Põhiprintsiibid

- **Ajastus on korrektsuse nõue, mitte jõudluse meeldiv lisa.** Hiline vastus võib olla vale vastus.
- **Kavandage halvima, mitte keskmise juhu jaoks.** Reaalaja garantiid toetuvad halvima juhu käitumisele, mitte tüüpilisele kiirusele.
- **Determinism võidab toorkiiruse.** Etteaimatav süsteem, mis alati täidab tähtaja, võidab kiirema, mis vahel jätab selle täitmata.
- **Ressursid on piiratud ja fikseeritud.** Eelarvestage mälu, protsessoritsükleid ja energiat sama teadlikult kui raha.
- **Ohutus ja turve on sisse inseneeritud, mitte hiljem lisatud.** Reguleeritud valdkondades peate oma tööd näitama, mitte ainult kvaliteeti väitma.
- **Riistvara on osa süsteemist.** Te ei saa tarkvara üle arutleda, arutlemata kiibi, andurite ja füüsika üle.
- **Välivärskendused on elutsükli võimekus, mitte järelmõte.** Maailmas olevad seadmed vajavad ohutut viisi paranduste saamiseks.

## Soovitused

### Klassifitseerige iga ajastusnõue kõvaks, kindlaks või pehmeks

Mitte kõik tähtajad ei ole võrdsed. Kõva reaalaja tähtaega ei tohi kunagi täitmata jätta, sest möödalaskmine põhjustab süsteemi rikke või kahju: mõelge mootori juhtimisele või lennupindadele. Kindel tähtaeg talub harvu möödalaskmisi, kuid hiline tulemus on kasutu ja visatakse minema. Pehme reaalaja tähtaeg halvendab väärtust graatsiliselt: veidi hilinev videokaader langetab kvaliteeti, kuid ei põhjusta katastroofi. Märkige iga ajastustundlik ülesanne selle klassiga, sest vaev, testimisrangus ja kulu erinevad tohutult. Kaks omadust kirjeldavad ajastuskäitumist. [Latentsus](https://en.wikipedia.org/wiki/Latency_%28engineering%29) on viivitus sündmuse ja vastuse vahel. [Värin](https://en.wikipedia.org/wiki/Jitter) (jitter) on selle latentsuse kõikumine ühest esinemisest järgmiseni. Kõvad reaalajasüsteemid hoolivad värina piiramisest sama palju kui latentsuse vähendamisest, sest etteaimatavus on see, mis laseb tõestada, et tähtaeg on alati täidetud.

### Valige oma täitmise alus teadlikult: RTOS või paljas riistvara

Teil on kaks peamist alust. Paljas riistvara püsivara töötab otse riistvaral ilma operatsioonisüsteemita, kasutades lihtsat tsüklit ja katkestuskäsitlejaid. See on kõige väiksem ja etteaimatavam valik ning sobib pisikestele seadmetele ühe selge ülesandega. [Reaalajaoperatsioonisüsteem](https://en.wikipedia.org/wiki/Real-time_operating_system) (RTOS) on väike operatsioonisüsteem, mis ajastab ülesandeid prioriteedi järgi ja garanteerib ajastuspiirid. See annab teile mitu ülesannet, ajastaja ja teenused nagu taimerid ning sõnumijärjekorrad, hoides ajastuse etteaimatavana. Valige RTOS, kui teil on mitu samaaegset ülesannet erinevate tähtaegadega. Valige paljas riistvara, kui seade on väga piiratud või ajastus peab olema tõestatavalt lihtne. Kõva reaalajatöö jaoks eelistage eelistuslikku prioriteedipõhist ajastajat ja analüüsige seda meetodiga nagu sagedusmonotoonne ajastamine, mis määrab prioriteedid ülesande sageduse järgi ja laseb tõestada, et ülesannete hulk on ajastatav.

### Eelarvestage mälu, protsessorit ja võimsust esmaklassiliste ressurssidena

Käsitlege iga napp ressurssi eelarvena kõva laega. Mälu puhul eelistage staatilist eraldamist dünaamilisele kuhjal, sest dünaamiline mälu võib killustuda ja ebaõnnestuda ettearvamatult halvimal hetkel. Paljud ohutusstandardid piiravad või keelavad kuhja kasutamise pärast käivitust just sel põhjusel. Protsessori puhul mõõtke [halvima juhu täitmisaega](https://en.wikipedia.org/wiki/Worst-case_execution_time) (WCET), pikimat aega, mille ülesanne võib võtta, ja ajastage selle arvu, mitte keskmise vastu. Võimsuse puhul pidage meeles, et paljud seadmed töötavad akust või koguvad energiat, seega kavandage töötsüklid, unerežiimid ja ärkamissündmused, et tabada energiaeelarvet, mis peab kestma kuid või aastaid. Kirjutage need eelarved üles ja vaadake need üle nagu iga muu nõue.

### Käsitlege katkestusi ja samaaegsust range distsipliiniga

[Katkestus](https://en.wikipedia.org/wiki/Interrupt) on riistvarasignaal, mis peatab praeguse töö käsitleja kohe käivitamiseks. Katkestused on viis, kuidas seadmed reageerivad maailmale koheselt, ja need on peen veaallikas. Hoidke käsitlejad võimalikult lühikesed: kinnitage sündmus, salvestage minimaalsed andmed ja lükake päris töö tavalisele ülesandele. Kuna katkestus võib käivituda mis tahes kahe käsu vahel, peate jagatud andmeid [võidujooksu olukordade](https://en.wikipedia.org/wiki/Race_condition) eest hoolikalt kaitsma. Kasutage lukuvabu tehnikaid, lühikesi kriitilisi lõike või hästi mõistetud primitiive ning kaitske end prioriteedi inversiooni vastu, kus madala prioriteediga ülesanne, mis hoiab lukku, blokeerib kõrge prioriteediga ülesande. See samaaegsus jagab peatüki 3.3 arutlust, kuid kitsama ajastuse ja ilma korduskatse ruumita.

### Kirjutage seadmedraiverid, mis isoleerivad riistvaradetaili

[Seadmedraiver](https://en.wikipedia.org/wiki/Device_driver) on tarkvarakiht, mis räägib konkreetse riistvaraosaga: andur, raadio, mootorikontroller. Hoidke riistvaraspetsiifiline kood puhta liidese taga, et ülejäänud tarkvara sõltuks stabiilsest abstraktsioonist, mitte registriaadressidest. See teeb koodi sihtmasinavälisel testitavaks, kergemini porditavaks, kui kiip otsa saab, ja lihtsamaks arutleda. Dokumenteerige iga eeldus ajastuse, baitide järjestuse ja riistvara veidruste kohta, sest need on detailid, mis põhjustavad välirikkeid. See on peatüki 2.9 konstrueerimisdistsipliin rakendatuna seal, kus vale bitt võib mootori seisata.

### Võtke kasutusele teie valdkonda reguleeriv funktsionaalse ohutuse standard

Kui teie seade võib kahjustada inimesi või vara, kehtib tõenäoliselt [funktsionaalse ohutuse](https://en.wikipedia.org/wiki/Functional_safety) standard ja see on sageli seadus. IEC 61508 on elektrooniliste süsteemide ohutuse üldstandard ja mitme teise lähtestandard. [ISO 26262](https://en.wikipedia.org/wiki/ISO_26262) reguleerib maanteesõidukite ohutust. [DO-178C](https://en.wikipedia.org/wiki/DO-178C) reguleerib tsiviillennunduse õhusõidukitarkvara. IEC 62304 reguleerib meditsiiniseadmete tarkvara. Kodeerimise jaoks on [MISRA C](https://en.wikipedia.org/wiki/MISRA_C) laialdaselt kasutatav reeglistik, mis piirab riskantseid C-keele funktsioone, et teha kood ohutumaks ja analüüsitavamaks. Need standardid nõuavad jälgitavust nõudest koodini ja testini, määratletud protsesse ja tõendeid, mida saate audiitorile või reguleerijale üle anda. Võtke õige standard kasutusele vara, sest paberi- ja tõenditee järelpaigaldamine hiljem on valus ja mõnikord võimatu.

### Testige simulatsiooni ja ahelasse kaasatud riistvaraga

Sardtarkvara ei saa testida nii, nagu veebirakendust testitakse. Ehitage kihiline strateegia. Käitage ühikteste tavalisel arvutil riistvaraabstraktsiooni liidese vastu. Kasutage simulatsiooni seadme ja selle keskkonna modelleerimiseks, kui päris riistvara on napp või ohtlik rakendada. Seejärel kasutage [ahelasse kaasatud riistvara](https://en.wikipedia.org/wiki/Hardware-in-the-loop_simulation) (HIL) testimist, kus päris kontroller töötab juhitava füüsilise süsteemi simuleeritud versiooni vastu, et saaksite ohutult testida rikkeolukordi nagu kinni kiilunud andur või äkiline koormus. Automatiseerige need testid oma torustikus, et iga muudatus kontrollitaks realistlikes tingimustes enne seadmeni jõudmist.

### Kavandage õhu kaudu uuendused ja seadme turve algusest peale

Väljal olevad seadmed vajavad parandusi, seega planeerige õhu kaudu (OTA) uuendusi: viisi uue püsivara turvaliseks edastamiseks üle võrgu. Ohutu OTA kavand allkirjastab iga uuenduse krüptograafiliselt, verifitseerib allkirja enne paigaldamist, uuendab aatomiliselt ja suudab pöörduda tagasi teadaoleva hea kujutise juurde, kui uus ei käivitu. Siduge see peatüki 4.3 turbeprintsiipidega, kohandatuna piiratud riistvarale. Kasutage riistvaralist usaldusjuurt ja turvalist käivitust, et töötaks ainult allkirjastatud püsivara. Krüpteerige andmed edastusel ja puhkeolekus. Muutke vaikimisi mandaadid ja keelake kasutamata liidesed. IoT-park on hajussüsteem tohutu ründepinnaga ja üksainus nõrk vaikeparool võib kompromiteerida miljoneid seadmeid korraga.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused / kulu |
|---|---|---|
| RTOS | Mitme ülesande käitamine, prioriteediajastus, ajastusteenused | Üldkulu, suurem jalajälg, õppimiskõver |
| Paljas riistvara | Väikseim, kõige etteaimatavam, täielik kontroll | Raske skaleerida paljudele ülesannetele, rohkem käsitööd |
| Staatiline eraldamine | Etteaimatav, killustumist pole, ohutusesõbralik | Vähem paindlik, kõik tuleb ette mõõta |
| Ametlik ohutussertifitseerimine | Õiguslik turulepääs, range tõend, suurem usaldus | Suur aja- ja rahakulu, aeglasem iteratsioon |
| OTA uuendused | Parandage ja täiustage väljal olevaid seadmeid, pikendage eluiga | Uuendustaristu, turbekoormus, tagasipööramise risk |

Peamine kompromiss on etteaimatavuse ja paindlikkuse vahel. Kõik, mis teeb üldotstarbelise süsteemi mugavaks (dünaamiline mälu, taustal prügikoristus, parima pingutuse ajastus, elastsed ressursid), töötab vastu garantiile, et ülesanne lõpeb alati õigeaegselt fikseeritud jalajäljes. Sard- ja reaalajainseneeria loobub teadlikult paindlikkusest, et osta determinismi ja ohutust. Oskus on kulutada see vahetus ainult seal, kus tähtaeg või risk seda tõesti nõuab, ja hoida paindlikud kiiremini liikuvad osad (nagu seadme pilve taustasüsteem) puhta piiri teisel poolel.

## Küsimused meeskonnaga arutamiseks

1. **Kas mõõdate oma ajastuskriitilistel radadel värinat või ainult keskmist latentsust?** Kõva reaalaja korrektsus toetub reageerimisaja kõikumise (värina) piiramisele, mitte ainult tüüpilise latentsuse vähendamisele, sest etteaimatavus on see, mis laseb tõestada, et tähtaeg on alati täidetud. Juhtimistsükkel madala keskmise, kuid aeg-ajalt suurte piikidega võib ikka tähtaja täitmata jätta ja kahju põhjustada ning keskmine peidab seda. Tooge iga ajastuskriitilise ülesande hajuvuse mõõtmised, halvim juht kaasa arvatud, ja märkige igaüks kõvaks, kindlaks või pehmeks, et testimisrangus vastaks möödalaskmise tagajärjele. Kõik, mis üldotstarbelistes süsteemides on mugav (dünaamiline mälu, prügikoristus, parima pingutuse ajastus), ründab etteaimatavust, seega jääb see kõvalt rajalt välja. Kui raporteerite ainult keskmisi, ei saa te ausalt väita, et kõva tähtaeg on täidetud.

2. **Kas teie RTOS-i-või-paljas-riistvara valik on endiselt õige ja kas suudate tõestada, et ülesannete hulk on ajastatav?** Täitmise alus on otsus, mida seadme kasvades uuesti vaadata: paljas riistvara on väikseim ja kõige etteaimatavam ühe selge töö jaoks, samas kui RTOS teenib oma üldkulu välja, kui teil on mitu samaaegset erinevate tähtaegadega ülesannet. Kõva reaalajatöö jaoks viitab peatükk eelistavale prioriteedipõhisele ajastajale, mida analüüsitakse meetodiga nagu sagedusmonotoonne ajastamine, mis laseb tõestada, et ülesanded mahuvad, mitte loota. Tooge praegune ülesannete hulk, nende sagedused ja halvima juhu täitmisajad ning kontrollige, kas ajastatavus tegelikult kehtib või on ülesanded vaikselt kogunenud üle selle, mida alus garanteerida suudab. Kaitske end prioriteedi inversiooni vastu, kus madala prioriteediga ülesanne, mis hoiab lukku, peatab kõrge prioriteediga ülesande. Aluse valimine harjumusest, mitte ülesannete hulgast, on viis, kuidas ajastusgarantiid vaikselt erodeeruvad.

3. **Kus täpselt asub piir deterministliku seadme ja paindliku pilve taustasüsteemi vahel ning kas see on piisavalt puhas, et ühel poolel kiiresti liikuda teist ohustamata?** Peatüki peamine kompromiss loobub paindlikkusest determinismi ja ohutuse ostmiseks ning oskus on kulutada see vahetus ainult seal, kus tähtaeg või risk seda tõesti nõuab. Puhas piir laseb turvakriitilisel püsivaral jääda konservatiivseks ja sertifitseerituks, samal ajal kui pilve taustasüsteem iteratsioone kiiresti teeb, nii et need kaks arenevad oma ohutus tempos. Tooge oma arhitektuur ja leidke see õmblus: mida tuleb tõestada deterministlikuna ja uuendada allkirjastatud verifitseeritud tee kaudu versus mida saab serveris iganädalaselt muuta. Joone hägustamine tirib pilvestiilis harjumused (dünaamiline eraldamine, parima pingutuse ajastus) juhtimisteele või aeglustab taustasüsteemi tarbetult püsivara rütmini. Piiri õigeks saamine hoiab nii ohutustõendi kui ka tarnekiiruse terviklikuna.

4. **Milline funktsionaalse ohutuse standard iga toodet reguleerib ja kui kaugel on praegune tõend sellest, mida audiitor aktsepteeriks?** Standard (IEC 61508, ISO 26262 maanteesõidukite jaoks, DO-178C õhusõidukitarkvara jaoks, IEC 62304 meditsiiniseadmete jaoks) on sageli seadus ja see nõuab jälgitavust nõudest koodini ja testini, mida te lõpus võltsida ei saa. Suure meeskonna jaoks on risk, et rühmad võtavad paberitee kasutusele ebaühtlaselt, nii et üks tootesari on auditivalmis, samas kui teine avastab poolel sertifitseerimisel, et selle nõudeid pole kunagi jälitatud. Vastupull on kiirus: täielik jälgitavus ja MISRA C jõustamine aeglustavad igapäevast iteratsiooni ning tähtaja surve all olev meeskond on kiusatuses tõendid „hiljem“ edasi lükata. Tooge praegune jälgitavusmaatriks, veel avatud staatilise analüüsi leiud ja aus lünkanalüüs sihttagatistaseme vastu. Ettevõtte ja riigi kontekstides lisage sertifitseerimise läbimisaeg ja audiitori ootused, sest tõendite järelpaigaldamine pärast kavandit on aeglane, kallis ja mõnikord võimatu ning nihkunud sertifitseerimine võib turulepääsu täielikult blokeerida.

5. **Kui homme leitaks väljal olevas seadmes tõsine defekt, kui kiiresti saaksite selle kogu pargis ohutult parandada ja kas olete tagasipööramist harjutanud?** Seade, mida te parandada ei saa, muutub püsivaks ohutuse ja turbe kohustuseks ning füüsiline tagasikutsumine maksab suurusjärke rohkem kui allkirjastatud õhu kaudu uuendus. Pinge on, et hooletu uuendusmehhanism on ise ründepind ja kivistamisrisk: OTA tee, mis paigaldab allkirjastamata kujutisi või ei suuda halba käivitust tagasi pöörata, võib muuta ühe halva väljalaske miljoniteks surnud üksusteks. Tooge oma uuenduskavand (krüptograafiline allkirjastamine, allkirja verifitseerimine enne paigaldamist, aatomiline paigaldamine, automaatne tagasipööramine teadaoleva hea kujutise juurde), turvalise käivituse ja riistvaralise usaldusjuure seis ning viimane kord, kui keegi tegelikult päris riistvaral tagasipööramist harjutas. Ettevõtte või avaliku pargi puhul lisage, kes vastutab allkirjastamisvõtmete eest ja kuidas kompromiteeritud võtme tühistaksite, sest lekkinud võti või jagatud vaikemandaat võib kogu pargi korraga kompromiteerida.

6. **Kas teie mälu-, protsessori- ja võimsuseelarved on kõvade lagedega kirja pandud ja kas teie testistrateegia rakendab nii simulatsiooni kui ka päris riistvara?** Reaalaja garantiid toetuvad halvima juhu täitmisajale ja fikseeritud ressursijalajäljele, mitte keskmisele käitumisele, seega on eelarvestamata kuhjaeraldus või testimata halvima juhu koormus see, kus determinism vaikselt erodeerub. Suure meeskonna jaoks on oht triiv: ülesanded kogunevad, mälu kasvab ja keegi ei oma eelarvet, kuni seade väljal pärast nädalate tööaega ebaõnnestub. Kompromiss on katvus versus kulu, sest ahelasse kaasatud riistvara rakk, mis süstib rikkeid nagu kinni kiilunud andur, on kallis ehitada, samas kui puhas simulatsioon peidab ajastusvigu, mis ilmnevad alles päris kiibil. Tooge dokumenteeritud eelarved, nende vastu mõõdetud halvima juhu täitmisajad ning tõend, et teie torustik käitab ühikteste abstraktsioonikihil, simulatsiooni ja ahelasse kaasatud riistvara enne väljalaset. Reguleeritud ja riigi keskkondades siduge see struktuurse testikatvusega, mida standard nõuab, sest audiitor tahab tõendit, et rikkeolukordi rakendati, mitte kinnitust, et keskmine juht nägi hea välja.

## Sektori vaade

**Idufirma.** Kiirus ja ellujäämine domineerivad, seega valige kerge RTOS või lihtne paljas riistvara tsükkel, keelake dünaamiline eraldamine pärast käivitust ja mõõtke oma ühe kriitilise tsükli halvima juhu aega, selle asemel et jahtida sertifitseerimiseelarvet, mida teil pole. Jätke ametlikud funktsionaalse ohutuse protsessid vahele, kui teie turg neid ei sunni, kuid ärge kunagi jätke vahele allkirjastatud õhu kaudu uuendusi automaatse tagasipööramisega: noor ettevõte ei ela üle väljal tagasikutsumist ja kaugparandus on vahe halva öö ja surnud toote vahel. Hoidke seadme püsivara väike ja konservatiivne, et teie napid insenerid ei hooldaks torustikku, mida nad endale lubada ei saa.

**Väikeettevõte.** Ilma sardsüsteemide spetsialistita personalis toetuge tõestatud moodulitele, võrdlusprojektidele ja tarnija RTOS-i distributsioonidele, mitte oma ajastaja või käivituslaaduri kirjutamisele. Raamistage ostmise-versus-ehitamise valik selle ümber, kes seadet järgmise kümnendi jooksul parandab: ostetud turbe- ja uuenduspinu, millele saate toetuda, võidab eritellimusliku, mida keegi järele jäänud ei suuda hooldada. Käsitlege vaikeparoole, avatud silumisliideseid ja allkirjastamata uuendusi rikete kui teid kõige tõenäolisemalt kahjustavatena, sest need on odavad ennetada ja laastavad väljal avastada.

**Suurettevõte.** Probleem on järjepidevus paljude tootesarjade ja meeskondade vahel: ühine täitmise aluse poliitika, ühised ressursieelarve mallid, jõustatud MISRA C ja staatiline analüüs ning üks sertifitseeritud õhu kaudu uuenduste ja turvalise käivituse platvorm, et iga rühm ei leiutaks seda uuesti. Eelarvestage funktsionaalse ohutuse ja ahelasse kaasatud riistvara koormus selgesõnaliselt, standardige riistvaraabstraktsiooni liides, et kiibi otsasaamine ei jätaks toodet lõksu, ning hallake pargi ajastustõendeid, ohutusartefakte ja turbeseisundit valitsetud varadena, mitte meeskonnapõhise rahvapärimusena. Üksainus nõrk vaikemandaat üle pargi on ettevõtte mastaabis kohustus, seega tsentraliseerige mandaatide ja võtmete haldus.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad iga valiku. Nõudke tarnijatelt õhusõiduki-, meditsiini- või kaitsetarkvara arendamist reguleeriva standardi (DO-178C, IEC 62304, IEC 61508) järgi ohule vastaval tagatistasemel ning jälgitavuse ja struktuurse katvuse tõendite üleandmist, mida audiitorid vaatavad. Nõudke turvalist käivitust, riistvaralist usaldusjuurt ja kontrollitud allkirjastatud väljauuenduse protsessi, sest kontrollimata uuendus lennu- või võrgusüsteemile on vastuvõetamatu. Eelistage lepinguid, mis annavad õigused lähtekoodile, ohutusartefaktidele ja võimaluse sertifitseerida uuesti teise tarnijaga, et tarnija pankrot ei jätaks lõksu süsteemi, millest avalikkus aastakümneid sõltub.

## Näited

**Idufirma.** Väike riistvara-idufirma, mis ehitab akutoitel õhukvaliteedi monitori, kirjutab oma püsivara kerge RTOS-i vastu fikseeritud ülesannete hulgaga ja ilma dünaamilise eraldamiseta pärast käivitust, nii et seade, mis tarnitakse, on seade, mis töötab aastaid nööpelemendil. Isegi ilma sertifitseerimiseelarveta mõõdab meeskond oma andurilugemise tsükli halvima juhu aega ja testib ühikut süstitud rikkeolukordadega pingi rakul enne iga väljalaset. Allkirjastatud õhu kaudu uuendused automaatse tagasipööramisega lasevad neil parandada defekti igas tarnitud üksuses, nii et halb lugemine väljal ei tähenda tagasikutsumist, mida noor ettevõte üle ei elaks.

**Suurettevõte.** Ühendatud sõidukite tootja ehitab elektroonilist pidurduskontrollerit. Kõva reaalaja juhtimistsükkel töötab RTOS-il sagedusmonotoonse ajastamise ja staatilise mäluga ning igal ülesandel on mõõdetud halvima juhu täitmisaeg. Meeskond arendab ISO 26262 järgi täieliku jälgitavusega nõudest koodini ja testini ning jõustab MISRA C staatilise analüüsiga igal sissekandel. Ahelasse kaasatud riistvara rakk taasesitab tuhandeid teestsenaariume, sealhulgas süstitud anduririkked, enne kui ükski püsivara tarnitakse. Allkirjastatud OTA uuendused lasevad ettevõttel parandada defekti kogu pargis ilma kalli tagasikutsumiseta, automaatse tagasipööramisega, kui auto uut kujutist ei käivita.

**Riigisektor.** Riiklik lennundusamet sertifitseerib uut lennuhaldusarvutit. Tarnija arendab õhusõidukitarkvara DO-178C järgi ohule vastaval tagatistasemel, tootes tõendeid nõuete ja struktuurse testikatvuse kohta, mida audiitorid vaatavad. Ajastus on tõestatud deterministlikuna halvima juhu koormuse all, piiratud katkestuslatentsusega ja ilma dünaamilise eraldamiseta pärast käivitust. Turvaline käivitus ja riistvaraline usaldusjuur tagavad, et töötab ainult allkirjastatud sertifitseeritud püsivara. Väljauuendused järgivad kontrollitud allkirjastatud protsessi, sest kontrollimata uuendus lennusüsteemile on vastuvõetamatu.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Äriargumendis domineerib rikke kulu ja turule pääsu kulu. Reguleeritud valdkondades ei saa te toodet üldse müüa ilma ohutussertifikaadita, seega on protsessikulu lihtsalt sisenemishind. Sellest kaugemal on väljal oleva riistvara defektid erakordselt kallid: füüsiline tagasikutsumine maksab palju rohkem kui pilvehotfix ning ohutusintsident kannab vastutust, regulatiivset trahvi ja mainekahju, mis võib toote sarja lõpetada. Ohutuse, determinismi ja uuendatavuse algusest sisseehitamine on odav võrreldes nende puudumise avastamisega väljal.

Raamistage investeeringutasuvus välditud tagasikutsumiste, kiirema sertifitseerimise ja pikema seadme eluea ümber. Töökindel OTA võimekus muudab paljud potentsiaalsed tagasikutsumised odavateks kaugparandusteks ja iga välditud tagasikutsumine võib tasuda kogu uuendusprogrammi eest. Range WCET analüüs ja ressursieelarvestamine lasevad teil tarnida odavamal riistvaral kindlalt, vähendades ühiku kulu suure pargi üle. Omamise kogukulu puhul pidage meeles, et need seadmed elavad aastaid või aastakümneid: hooldus, turbepaigaldamine ja toe koormus (peatükk 3.7) ületavad algset ehitust kordades. Uuendatavuse, selge riistvaraabstraktsiooni ja dokumenteeritud eelarvete kavandamine hoiab selle pika sabaga taskukohasena.

## Antimustrid ja lõksud

- **Keskmise juhu optimeerimine.** Tähtaja „tavaliselt“ täitmine on kõva reaalaja nõude rikkumine.
- **Dünaamiline eraldamine juhtimisteel.** Kuhja killustumine põhjustab rikke, mis ilmneb alles nädalate tööaja järel.
- **Paksud katkestuskäsitlejad.** Raske töötluse panemine katkestuse sisse lõhub teie ajastuseelarve ja loob võidujooksu olukordi.
- **Standardi eiramine kuni auditini.** Jälgitavuse ja tõendite hiline järelpaigaldamine on aeglane, kallis ja mõnikord võimatu.
- **Tarnimine ilma uuenduseta.** Seade, mida te parandada ei saa, muutub püsivaks turbe- ja ohutuskohustuseks.
- **Vaikeparoolid ja avatud liidesed.** Üks nõrk mandaat muudab IoT-pargi robotvõrguks.
- **Testimine ainult simulaatoris või ainult riistvaral.** Kumbki peidab vigu, mille teine tabaks; vajate mõlemat.
- **Riistvara käsitlemine kellegi teise probleemina.** Ajastus, baitide järjestus ja anduri veidrused on siin tarkvara mured.

## Küpsusmudel

- **Tase 1: algatamine.** Ajastusele loodetakse, seda ei analüüsita. Mälu eraldatakse dünaamiliselt soovi järgi. Funktsionaalse ohutuse standardit ei järgita. Testimine on käsitsi ja ainult seadmel. Seadmeid ei saa pärast tarnimist uuendada, nii et väljadefekt tähendab tagasikutsumist või püsivat kohustust.
- **Tase 2: arendamine.** Mõnel ülesandel on mõõdetud ajastus ja paigas on baas-RTOS või struktureeritud tsükkel, kuid praktika varieerub meeskonniti. Kodeerimisjuhised eksisteerivad, kuid neid ei jõustata. Testimine hõlmab veidi simulatsiooni. Käsitsi riskantne uuendustee eksisteerib mõnel tootel ja mitte teistel. Häid harjumusi on, kuid need on ebajärjekindlad ja miski ei garanteeri, et järgmine tootesari neid pärib.
- **Tase 3: standardimine.** Ajastusnõuded on klassifitseeritud kõvadeks, kindlateks või pehmeteks ning analüüsitud halvima juhu täitmisaja ja ajastatavuse meetodiga, dokumenteeritud ja jõustatud kogu organisatsioonis. Mälu, protsessori ja võimsuse ressursieelarved on kirja pandud kõvade lagedega. Reguleerivat funktsionaalse ohutuse standardit järgitakse jälgitavusega nõudest koodini ja testini ning MISRA C või samaväärset jõustatakse staatilise analüüsiga igal sissekandel. Ahelasse kaasatud riistvara testimine töötab torustikus. Allkirjastatud aatomilised õhu kaudu uuendused tagasipööramise ja turvalise käivitusega on nõutav baastase kõikjal.
- **Tase 4: juhtimine.** Organisatsioon mõõdab ja juhib oma sardomandit lähtetasemete suhtes. See jälgib halvima juhu täitmisaja varusid, värina jaotusi, tähtaja möödalaskmise määrasid, mälu ja võimsuse varu, veel avatud staatilise analüüsi leide, sertifitseerimistõendite katvust ning õhu kaudu uuenduste edu- ja tagasipööramismäärasid ning võrdleb neid kokkulepitud sihtidega. Triiv ressursi- või ajastuseelarvest käivitab tegutsemise enne seadme ebaõnnestumist väljal ja väljalase-jätka-või-peata otsused toetuvad nendele andmetele, mitte hetke otsustusele. Juhid näevad, millised tootesarjad on auditivalmis ja millised kalduvad tähtaja möödalaskmise või lõhutud eelarve poole.
- **Tase 5: orkestreerimine.** Determinismi, ohutustõendeid ja turvet verifitseeritakse pidevalt ja automatiseeritult. Rikete süstimine ja ahelasse kaasatud riistvara töötavad igal muudatusel ning sertifitseerimisartefakte genereeritakse protsessi kõrvalsaadusena. Parki jälgitakse, parandatakse ja uuendatakse ohutult mastaabis kogu pika teenindusaja jooksul. Organisatsioon kohandab oma täitmise aluseid, ressursieelarveid ja standardite kasutuselevõttu, kui kiibid otsa saavad, ohud arenevad ja regulatsioonid muutuvad, tasakaalustades kogu seadmete portfelli ümber tõendi põhjal, mitte reageerides igale kriisile eraldi.

## Arutelumõtted

1. Millised teie seadme ülesanded on tõeliselt kõva reaalaja ja kas suudate tõestada, et igaüks alati täidab oma tähtaja?
2. Kas teate oma kriitilise juhtimistsükli halvima juhu täitmisaega või ainult selle keskmist?
3. Milline funktsionaalse ohutuse standard teie toodet reguleerib ja kui kaugel on teie praegune tõend sellest, mida see nõuab?
4. Kui homme leitaks väljal olevas seadmes tõsine defekt, kuidas te selle parandaksite ja kui kiiresti?
5. Kus eksisteerib dünaamiline mälueraldus teie juhtimisteel endiselt ja mis juhtub, kui see tunnil 1000 ebaõnnestub?
6. Kuidas peaks teie IoT-park vastu ründajale, kes leidis ühe jagatud vaikemandaadi?

## Põhijäreldused

- Sardtarkvara töötab piiratud riistvaral ja reaalaja korrektsus sõltub ajastusest, mitte ainult õigest vastusest.
- Klassifitseerige iga tähtaeg kõvaks, kindlaks või pehmeks ning kavandage halvima juhu ajastuse, piiratud värina ja determinismi jaoks toorkiiruse asemel.
- Valige RTOS või paljas riistvara teadlikult ning eelarvestage mälu, protsessorit ja võimsust fikseeritud esmaklassiliste ressurssidena.
- Hoidke katkestuskäsitlejad pisikesed, kaitske jagatud andmeid ja isoleerige riistvara puhaste testitavate draiveriliideste taha.
- Võtke funktsionaalse ohutuse standard, mida teie valdkond nõuab, kasutusele vara (IEC 61508, ISO 26262, DO-178C, IEC 62304, MISRA C), täieliku jälgitavusega.
- Testige simulatsiooni ja ahelasse kaasatud riistvaraga ning ehitage turvalised allkirjastatud tagasipööramisvõimelised OTA uuendused ja seadme turve algusest peale.

## Viited ja lisalugemine

- IEC 61508, *Functional Safety of Electrical/Electronic/Programmable Electronic Safety-related Systems*
- ISO 26262, *Road Vehicles: Functional Safety*
- RTCA DO-178C, *Software Considerations in Airborne Systems and Equipment Certification*
- IEC 62304, *Medical Device Software: Software Life Cycle Processes*
- MISRA, *MISRA C: Guidelines for the Use of the C Language in Critical Systems*
- Michael Barr ja Anthony Massa, *Programming Embedded Systems*
- Elecia White, *Making Embedded Systems*
- Jane W. S. Liu, *Real-Time Systems*
- Giorgio Buttazzo, *Hard Real-Time Computing Systems: Predictable Scheduling Algorithms and Applications*
- Colin Walls, *Embedded Software: The Works*
- Philip Koopman, *Better Embedded System Software*
- OWASP Internet of Things (IoT) turbejuhised
