# 3.5 Skaleeritavus, jõudlus ja vastupidavus

## Ülevaade ja motivatsioon

[Skaleeritavus](https://en.wikipedia.org/wiki/Scalability), jõudlus ja vastupidavus on kolm eraldi omadust ning inimesed ajavad need sageli segi. **Jõudlus** on see, kui kiiresti süsteem vastab ja kui palju tööd see ressursiühiku kohta teeb. **Skaleeritavus** on see, kui hästi see säilitab jõudluse koormuse kasvades. **Vastupidavus** on see, kui hästi see töötab edasi või halveneb graatsiliselt, kui asjad ebaõnnestuvad. Süsteem võib olla kiire, kuid mitteskaleeruv (suurepärane väikesel koormusel, kukub suurel kokku), skaleeruv, kuid habras (käsitleb mahtu, kuid kukub ümber, kui üks komponent rikki läheb) või vastupidav, kuid aeglane. Suur organisatsioon vajab kõiki kolme, algusest peale sisse kavandatuna, sest mis tahes neist järelpaigaldamine pärast käivitamist on kallis ja häiriv.

Ettevõtte ja riigi süsteemide puhul on nende valesti tegemise tagajärjed avalikud ja rängad. Mõelge toetuste portaalile, mis kukub kokku uue skeemi esimesel päeval, maksudeklaratsioonide süsteemile, mis aegub tähtajal, või maksete platvormile, mis läheb alla ostuhooaja tipus. Need on rikked, mis jõuavad pealkirjadesse, käivitavad uurimisi ja õõnestavad avalikku usaldust. Neid süsteeme tabab ka väga piigiline, sageli seaduslikult ajastatud koormus (esitamistähtajad, registreerimisaknad, palgapäevad) ning ranged kättesaadavuse ja taastamise kohustused. Peate planeerima mahtu etteaimatavate hoogude jaoks, halvenema graatsiliselt ennustamatute korral ja taastuma pärast katastroofi määratletud aja- ja andmekaopiirides. See on inseneeria avaliku vastutuse mõõtmega.

See peatükk käsitleb horisontaalset versus vertikaalset skaleerimist, olekutust ja [killustamist](https://en.wikipedia.org/wiki/Shard_(database_architecture)) mastaabi võimaldajatena, [koormusjaotust](https://en.wikipedia.org/wiki/Load_balancing_(computing)), [automaatskaleerimist](https://en.wikipedia.org/wiki/Autoscaling) ja mahuplaneerimist, jõudlusinseneeriat selgesõnaliste eelarvetega, vastupidavusmustreid ja [kaoseinseneeriat](https://en.wikipedia.org/wiki/Chaos_engineering) ning mitme piirkonna [avariitaastet](https://en.wikipedia.org/wiki/Disaster_recovery), mida raamistavad RTO, RPO ja talitluspidevus. Ühendav sõnum on, et need omadused on teadliku kavandamise ja pideva testimise, mitte lootuse tulemus.

*Vt ka:* peatükk 3.3 (hajussüsteemid), peatükk 9.1 (saidi töökindluse inseneeria) ja peatükk 9.2 (jälgitavus ja seire).

## Põhiprintsiibid

- **Kavandage horisontaalseks, mitte vertikaalseks skaleerimiseks.** Vertikaalsel skaleerimisel on lagi ja [üksikrikkepunkt](https://en.wikipedia.org/wiki/Single_point_of_failure); horisontaalne skaleerimine on see, kuidas jõuate suure vastupidava mastaabini.
- **Olekutus on horisontaalse skaleerimise võimaldaja.** Kui iga päring võib minna igale eksemplarile, saate mahtu vabalt lisada ja eemaldada.
- **Te ei saa parandada seda, mida ei mõõda.** Jõudlustööd juhivad profileerimine ja koormustestimine selgesõnaliste eelarvete vastu, mitte kunagi oletused.
- **Kõik ebaõnnestub; kavandage selleks.** Eeldage, et komponendid lähevad rikki, ja ehitage nii, et süsteem elab nende rikke üle.
- **Graatsiline halvenemine võidab kõva rikke.** Osaliselt töötav süsteem, mis loobub mittevajalikest funktsioonidest, on parem kui täielik katkestus.
- **Maht on planeeritud, hood on neelatud.** Prognoosige etteaimatavat koormust; kasutage ülejäänu jaoks automaatskaleerimist ja varu.
- **Taastamise eesmärgid on ärilised otsused.** Äri valib RTO ja RPO kulu vastu ning seejärel inseneeritakse need.
- **Testige vastupidavust teadlikult.** Te ei tea, et süsteem on vastupidav, enne kui olete selle meelega rikki teinud.

## Soovitused

### Eelistage horisontaalset skaleerimist ja kavandage olekuta teenused

Vertikaalne skaleerimine (suuremad masinad) on lihtne ja mõnikord õige esimene samm, kuid see jõuab kõva laeni, läheb ülaosas ebaproportsionaalselt kalliks ja jätab üksikrikkepunkti. **Horisontaalne skaleerimine** (rohkem masinaid koormusjaotaja taga) skaleerub palju kaugemale ja parandab kättesaadavust, sest ühe eksemplari kaotus on üleelatav. Eeltingimus on **olekutus**. Ärge hoidke eksemplaril kliendi sessiooni- ega päringuolekut; viige see ühisesse hoidlasse (andmebaas, vahemälu, sõnum). Olekuta teenuseid saab vabalt lisada, eemaldada, asendada ja koormust jaotada, mis teebki võimalikuks nii automaatskaleerimise kui ka veerevad juurutused. Kus olek tuleb jaotada, **killustage** võtmega, mis jaotab koormuse ühtlaselt ja hoiab seotud andmed samal killul.

### Jaotage koormust, skaleerige automaatselt ja planeerige mahtu

Pange **koormusjaotaja** iga skaleeritud kihi ette liikluse jaotamiseks ja tervisekontrollide kaudu mittetervetest eksemplaridest mööda marsruutimiseks. Seadistage **automaatskaleerimine** lisama mahtu, kui juhtiv indikaator (CPU, päringujärjekorra sügavus, latentsus) ületab läve, ja eemaldama selle, kui koormus langeb. Häälestage skaleerimise kiirus ja jahtumisajad nii, et te ei jääks piigist maha ega võnguks. Automaatskaleerimine ei asenda **mahuplaneerimist**. Etteaimatavate ärikriitiliste hoogude jaoks (maksutähtajad, registreerimisperioodid, müügiüritused) prognoosige koormus, varustage või soojendage maht ette ja tehke koormustest sellele sihtmärgile varakult. Automaatskaleerimine üksi ei suuda koheselt reageerida astmelisele muutusele ja külmkäivitused lisavad latentsuse täpselt siis, kui teil seda kõige vähem lubada on. Hoidke alati varu. 100% juures töötamine ei jäta ruumi piikide ega rikete neelamiseks.

### Inseneerige jõudlus selgesõnaliste eelarvete vastu

Seadke **jõudlusbüdžetid** (konkreetsed sihid nagu p95 API latentsus alla 200 ms, leht interaktiivne alla 2 sekundi või tehingukulu alla läve) ja jõustage need testimisel ja seires, et taandarengud kukutaksid torustiku, mitte ei jõuaks kasutajateni. Juhtige optimeerimist **mõõtmisega**. Profileerige tegeliku pudelikaela leidmiseks, mis on harva seal, kus arvate, ja tehke koormustest, et leida, kus süsteem katki läheb ja kuidas see selle piiri lähedal käitub. Keskenduge kriitilisele teele ja sabale (p95/p99), sest mahus domineerivad sabalatentsused kasutajakogemust. Optimeerige suurim pudelikael esimesena, mõõtke uuesti ja lõpetage, kui eelarve on täidetud. Juba piisava koodi liigoptimeerimine on raisatud vaev.

### Ehitage sisse vastupidavusmustrid ja valideerige kaoseinseneeriaga

Rakendage hajussüsteemide vastupidavusmustreid: ajalõpud, piiratud korduskatsed taganemisega, [kaitselülitid](https://en.wikipedia.org/wiki/Circuit_breaker_design_pattern) (mis ebaõnnestuvad kiiresti, kui sõltuvus pole terve) ja vaheseinad (mis isoleerivad ressursikogumid, nii et üks rike ei saa ülejäänut ammendada), pluss **graatsiline halvenemine** (loobuge mittevajalikest funktsioonidest või lihtsustage neid stressi all: lülitage soovitused välja, serveerige vahemällu salvestatud sisu, järjestage mitteurgentne töö) ja **koormuse hülgamine** (lükake ülearused päringud tagasi või piirake neid, et kaitsta tuuma, mitte täielikult kokku kukkuda). Kõrvaldage üksikrikkepunktid ülemäärasusega igal kihil. Seejärel **valideerige** vastupidavust kaoseinseneeriaga. Süstige rikkeid meelega (tapke eksemplare, lisage latentsust, katkestage sõltuvus, ebaõnnestage tsoon) kontrollitud katsetes, alustades testis ja küpsedes tootmise harjutuspäevadeni, et tõestada süsteemi käitumist kavandatud viisil. Vastupidavus, mida pole kunagi testitud, on ainult hüpotees.

### Planeerige mitu piirkonda, avariitaaste ja talitluspidevus

Otsustage taastamise eesmärgid selgesõnaliselt: **RTO** (taastumisaja eesmärk, kui kaua võite olla maas) ja **RPO** (taastepunkti eesmärk, kui palju andmeid võite endale lubada kaotada). Need on ärilised otsused otseste kuluimplikatsioonidega ja need juhivad arhitektuuri. Võimalused ulatuvad kulult ja kiiruselt: varundamine ja taastamine (odavaim, aeglaseim), pilootlamp, soe ooterežiim ja aktiiv-aktiiv mitme piirkonna lahendus (kalleim, peaaegu null RTO/RPO). Valige tase, mille iga süsteemi kriitilisus õigustab. Mitte kõik ei vaja aktiiv-aktiivi. Replitseerige andmeid piirkondade vahel kooskõlas valitud RPO-ga, automatiseerige tõrkesiire ja, eelkõige, **testige tõrkesiiret regulaarselt**. Testimata avariitaaste ebaõnnestub usaldusväärselt, kui seda lõpuks vaja on. Mähkige see kõik **talitluspidevuse plaani**, mis hõlmab inimesi, suhtlust ja käsitsi varulahendusi, mitte ainult tehnoloogiat.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused |
|---|---|---|
| Vertikaalne skaleerimine | Lihtne, koodimuudatust pole, väike algne vaev | Kõva lagi, ülaosas kallis, üksikrikkepunkt |
| Horisontaalne skaleerimine | Peaaegu piiramatu mastaap, parandab kättesaadavust | Nõuab olekutust, koormusjaotust, rohkem käitamist |
| Automaatskaleerimine | Sobitab kulu nõudlusega, käsitleb muutuvat koormust | Reageerib viivitusega; külmkäivitused; võib võnguda, kui valesti häälestatud |
| Aktiiv-aktiiv mitu piirkonda | Peaaegu null RTO/RPO, elab üle piirkonna kaotuse | Kõrgeim kulu ja keerukus, raske andmete järjepidevus |
| Varundamine ja taastamine DR | Odavaim, lihtsaim | Pikk RTO, suurem andmekao aken |

Keskne kompromiss on kulu versus kindlus. Iga skaleeritavuse varu, jõudluse ja taastevõime juurdekasv maksab raha ja keerukust ning tulu on mittelineaarne. Minek 99,9%-lt 99,99% kättesaadavusele või tunni RTO-lt sekunditele võib kulu korrutada. Distsipliin on mõõta iga investeering süsteemi tegeliku kriitilisuse ning äri katkestuse ja andmekao taluvusega, mitte inseneerida refleksiivselt kõike kõrgeimale tasemele. Kodanikele suunatud maksesüsteem väärib aktiiv-aktiiv ülemäärasust; sisemine aruandlustööriist mitte.

## Küsimused meeskonnaga arutamiseks

1. **Kui teie viimane tõsine intsident juhtus, kumb kolmest (jõudlus, skaleeritavus, vastupidavus) tegelikult ebaõnnestus ja kas parandasite õige?** Peatükk eraldab need teadlikult: süsteem võib olla kiire, kuid koormuse all kokku kukkuda, skaleeruda, kuid ümber kukkuda, kui üks komponent sureb, või üle elada rikkeid, olles aeglane. Meeskonnad diagnoosivad sageli valesti, lisades mahtu vastupidavusprobleemile või kõvendades süsteemi, mis oli lihtsalt hoo jaoks alavarustatud. Käige läbi kaks viimast tõsist intsidenti ja nimetage, milline omadus katki läks ja mida vastus tegelikult parandas. Vahetegemine muudab lahendust: olekutus ja killustamine mastaabi jaoks, ülemäärasus ja kaitselülitid vastupidavuse jaoks, profileerimine ja eelarved jõudluse jaoks. Õige kategooria tabamine on erinevus ravile kulutamise ja sümptomile kulutamise vahel.

2. **Kas jõudluse taandarengud kukutavad teie torustiku või jõuavad need kasutajateni enne, kui keegi märkab?** Jõudlusbüdžett (p95 latentsus, lehe interaktiivseks muutumise aeg, tehingukulu) kaitseb kasutajaid ainult siis, kui seda jõustatakse automaatselt, nii et seda rikkuv muudatus kukutab ehituse, mitte ei tarnita. Suures meeskonnas paljude panustajatega hiilib latentsus sisse tuhandest väikesest sissekandest ja ilma väravata laguneb saba aeglaselt, kuni käivitus selle paljastab. Tooge oma praegused eelarved ja kontrollige, kas need on ühendatud CI-ga ja seirega ning kas need sihivad p95 ja p99, mitte keskmisi, sest saba on see, mida kasutajad mahus tunnevad. Kus eelarvet pole, on selle seadmine esimene käik. Jõustamine on see, mis muudab hea kavatsuse omaduseks, mis üle elab meeskonna kasvu.

3. **Mis kaob stressi all esimesena ja kas kavandasite selle järjekorra või avastate selle katkestuses?** Graatsiline halvenemine ja koormuse hülgamine tähendavad, et süsteem loobub mittevajalikust tööst tuuma kaitsmiseks, kuid ainult siis, kui olete ette otsustanud, mis on oluline. Kodanikule suunatud teenuse puhul on see järjestus sageli poliitikaotsus: maksudeklaratsiooni esitamine peab ellu jääma, isegi kui olekuvaated ja ajaloolised otsingud pimedaks lähevad. Kui keegi pole valinud, loobub süsteem sellest, mis esimesena ebaõnnestub, mis võib olla täpselt see, mida kasutajad kõige rohkem vajavad. Loetlege oma funktsioonid prioriteedi järjekorras ja kinnitage, et arhitektuur saab madala prioriteediga funktsioonid (vahemällu salvestatud vastused, väljalülitatud soovitused, järjekorda pandud mitteurgentne töö) maha jätta, viimata kriitilist teed kaasa. Seejärel testige seda päris koormuse all, sest testimata halvenemine on ainult lootus.

4. **Mis on teie kriitilisima süsteemi RTO ja RPO, kes need numbrid tegelikult valis ja millal viimati tõestasite, et suudate neid täita?** Taastumisaja eesmärk (kui kaua võite olla maas) ja taastepunkti eesmärk (kui palju andmeid võite endale lubada kaotada) on ärilised otsused otseste kuluimplikatsioonidega, kuid suures meeskonnas leiutab need sageli see, kes käitusjuhendi kirjutas, mitte need, kes teenuse eest vastutavad. Vastuvool on kulu versus kindlus: RTO kahandamine tunnilt sekunditele või RPO minutitelt nullile võib taristuarve korrutada, nii et õige number on see, mille eest äri tegelikult maksab, mitte kõige muljetavaldavam. Tooge dokumenteeritud eesmärgid, viimase päris tõrkesiirde testi kuupäev ning selle testi mõõdetud aeg ja andmekadu, sest testimata eesmärk on soov. Ettevõtte ja riigi keskkondades võivad need numbrid olla seatud seaduse, lepingu või SLA-ga, seega nimetage, kes need kinnitab ja kas viimane proov täitis kohustuse või vaikselt jäi sellest maha.

5. **Kas teie suurima etteaimatava hoo puhul toetute automaatskaleerimise reageerimisele hetkes või olete prognoosinud koormuse, varustanud ette ja koormustestinud selle sihini?** Automaatskaleerimine reageerib viivitusega ja külmkäivitused lisavad latentsuse täpselt siis, kui seda kõige vähem lubada saab, seega on teadaolev astmeline muutus (esitamistähtaeg, registreerimisaken, müügiüritus) just juhtum, kus reaktiivne skaleerimine ebaõnnestub ja teadlik mahuplaneerimine võidab. Pinge on kulu: tipu jaoks mahu soojendamine tähendab varu eest maksmist, mis on suurema osa aastast jõude, ja kiusatus on loota, et automaatskaleerimine katab selle tasuta. Tooge eelmise aasta tipunumbrid, selle aasta kasvuga prognoos ja koormustesti tulemused, mis on tehtud selle prognoosi kordsel, mitte tänase keskmise liikluse juures. Seaduslikult ajastatud hoo ees seisva riigi- või ettevõtteteenuse puhul lisage vale tegemise tagajärg, sest toetuste portaal või maksusüsteem, mis esimesel päeval kokku kukub, muutub avalikuks uurimiseks, mitte lihtsalt aeglaseks pärastlõunaks.

6. **Kas olete kunagi meelega tootmises komponendi rikki teinud ja kas iga süsteemi ülemäärasuse tase vastab tema kriitilisusele ja kulule?** Vastupidavus, mida pole kunagi testitud, on hüpotees ning tasemed, mida saate osta, ulatuvad odavast varundamisest ja taastamisest soojas ooterežiimis kalli aktiiv-aktiiv mitme piirkonnani, seega distsipliin on kulutada kindlust seal, kus see on õigustatud, mitte kullata kõike või mitte kaitsta midagi. Vastukaalud on kahjustusulatus ja eelarve: kaoskatsetel peavad olema kaitsepiirded ja katkestuslüliti ning aktiiv-aktiiv sisemise aruandlustööriista jaoks on raiskamine, samas kui ainult varundamine maksete platvormi jaoks on hooletus. Tooge oma üksikrikkepunktide inventuur, iga kriitilise süsteemi ülemäärasuse tase ning tõend viimase kontrollitud rikete süstimise ja selle paljastatu kohta. Ettevõtte ja riigi portfellides vastendage iga tase dokumenteeritud kriitilisuse hinnanguga, et audiitor näeks raha järgimas riski, ja et keegi ei peaks kulutust esimest korda kaitsma katkestuse ajal.

## Sektori vaade

**Idufirma.** Te ei saa ennustada, kas käivitus toob viiskümmend registreerumist või viiskümmend tuhat, seega ostke mastaap, mitte ärge ehitage seda: käitage olekuta teenuseid hallatud koormusjaotaja taga ja laske platvormil päringumäära järgi automaatselt skaleeruda. Seadke üks tagasihoidlik jõudlusbüdžett ja valige hallatud andmehoidlad, et piik ei sunniks kell 2 öösel ümberarhitekteerima. Jätke praegu vahele mitme piirkonna avariitaaste ja kaosprogrammid; hoidke testitud varukoopiad ja kulutage napp inseneride tähelepanu tootele, mitte ülemäärasusele, mida teie liiklus veel ei õigusta.

**Väikeettevõte.** Ilma töökindlusspetsialisti ja kitsa eelarvega kaldub ostu-versus-ehitamise valik tugevalt ostu poole: hallatud platvorm või serverivaba pinu teeb skaleerimisest ja tõrkesiirdest pakkuja töö ning üks hästi käitatud piirkond on tavaliselt piisav. Raamistage vastupidavus väikese hulga konkreetsete lubadustena, mida saate pidada, näiteks öine varukoopia, millest olete tegelikult korra taastanud, ja realistlik taastumisaken, mille olete klientidele edastanud. Vältige aktiiv-aktiivi või pideva koormustestimise eest maksmist, mida teil pole liiklust ega töötajaid õigustamiseks.

**Suurettevõte.** Probleem on järjepidevus paljude meeskondade vahel: standardige CI-s jõustatud jõudlusbüdžetid, ühine vastupidavusmustrite teek (ajalõpud, kaitselülitid, vaheseinad) ja iga süsteemi dokumenteeritud ülemäärasuse tase, mis on seotud selle kriitilisusega. Hoidke aktiiv-aktiiv mitme piirkonna lahendus esimese taseme teenuste jaoks, käitage kaoseinseneeria programmi kaitsepiirete ja tootmise harjutuspäevadega ning käsitlege teadaolevate hoogude mahuplaneerimist ajastatud distsipliinina, mitte järelmõttena. Valitsege RTO-d ja RPO-d keskselt, et igal kriitilisel süsteemil oleksid omatud, testitud eesmärgid, mida audiitor saab kontrollida.

**Riigisektor.** Koormus on sageli seaduslikult ajastatud ja kättesaadavuskohustused on seadusest tulenevad, seega mahuplaneerimine ei saa toetuda automaatskaleerimise reageerimisele hetkes: prognoosige tähtaja hoog, varustage ette ja tehke koormustest prognoosist kaugelt kõrgemale. Hange peaks määrama RTO, RPO ja harjutatud tõrkesiirete ajakava lepingulisteks nõueteks, mitte tarnija lubadusteks, ning vältima ühe piirkonna lukustust kriitiliste teenuste puhul. Otsustage ette, milline tee on õiguslikult oluline (deklaratsiooni esitamine, toetuse taotlemine), et halvenemine loobuks esimesena olekuvaadetest ja otsingutest, ning olge avalikkusega katkestuste ja taastumise osas läbipaistev, mitte lootke, et keegi ei märka.

## Näited

**Idufirma.** Väike idufirma, mis käivitub Product Huntis, ei saa ennustada, kas see saab viiskümmend registreerumist või viiskümmend tuhat, seega hoiab oma teenused olekuta hallatud koormusjaotaja taga ja laseb platvormil päringumäära järgi automaatselt skaleeruda. See seab ühe tagasihoidliku jõudlusbüdžeti (lehed vastavad alla 300 ms 95. protsentiilis) ja valib hallatud andmebaasi, et liiklusepiik ei sunniks kell 2 öösel ümberarhitekteerima. Kui käivituspäeva hoog tõesti saabub, läheb sait veidi aeglasemaks, mitte ei kuku ümber, ning meeskond veedab päeva uute kasutajatega rääkides, mitte katkestusega võideldes.

**Suurettevõte.** Voogedastusmeedia ettevõte käitab olekuta teenuseid mitmes piirkonnas ülemaailmse koormusjaotuse taga, automaatskaleerides päringumäära järgi, et järgida igapäevast õhtutippu. Jõudlusbüdžetid väravad iga väljalaske p99 käivituslatentsuse järgi. Piirkondliku rikke korral nihkub liiklus automaatselt tervetesse piirkondadesse ning mittevajalikud funktsioonid (isikupärastatud kaanepildid, soovituste värskendus) halvenevad esimesena, et kaitsta taasesitust. Ettevõte teeb tootmises pidevaid kaoskatseid, lõpetades rutiinselt eksemplare ja süstides latentsust, nii et päris rikked on harjutustest eristamatud ega põhjusta kliendile nähtavat katkestust.

**Riigisektor.** Maksuamet teab, et selle esitamissüsteemi ootab igal aastal massiivne seaduslikult fikseeritud tähtaja hoog. Selle asemel et toetuda automaatskaleerimise reageerimisele hetkes, prognoosib see tipukoormuse varasemate aastate põhjal, varustab mahu nädalaid ette ja teeb koormustesti 150%-ni prognoosist. Arhitektuur on olekuta koormusjaotajate taga soojas ooterežiimis teise piirkonnaga. RTO ja RPO on seatud poliitikaga (esitatud deklaratsioonide puhul mitte üle 15 minuti katkestust ja peaaegu null andmekadu) ning tõrkesiiret harjutatakse kord kvartalis. Äärmise koormuse all loobutakse mittekriitilistest funktsioonidest (olekuvaated, ajaloolised otsingud) esimesena, et deklaratsiooni esitamine, seaduslikult oluline tee, jääks kättesaadavaks.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Skaleeritavus, jõudlus ja vastupidavus on klassikalised juhtumid, kus rikke kulu ületab ennetuse kulu tohutult. Kuid ennetus on eelarves nähtav ja rike on ainult potentsiaalne, mistõttu need on krooniliselt alarahastatud kuni esimese katastroofini. Kasutuselevõtu kulu on päris: ülemäärane taristu, mitme piirkonna maht, koormustestimise ja kaostööriistad ning inseneride aeg olekutuse ja vastupidavusmustrite ehitamiseks. Mitteinvesteerimise kulu on tuntud katkestus nõudlustipul: kaubanduses minutite kaupa kaotatud tulu, riigis täitmata seadusest tulenevad kohustused ja avalik uurimine, [teenustaseme lepingu](https://en.wikipedia.org/wiki/Service-level_agreement) (SLA) trahvid ning püsiv mainekahju.

Esitage juhtkonnale argument numbritega, mida äri juba mõistab. Hinnake ühe tunni katkestuse kulu tipus (kaotatud tehingud, trahvid, heastamine, maine), seejärel võrrelge seda iga-aastase ülemäärasuse ja testimise kuluga, mis seda ennetab. Kriitiliste süsteemide puhul on ennetus peaaegu alati murdosa ühest suurest intsidendist. Siduge RTO ja RPO selgesõnalise rahaga: kui palju tulu või tehinguid katkestuse tunnis ja kui palju andmekadu on õiguslikult või äriliselt talutav. Esitage jõudlust tulu- ja rahulolu hoovana, sest kiiremad süsteemid konverteerivad paremini ja maksavad tehingu kohta vähem, ning esitage vastupidavust kindlustusena, mille preemia on kaetud kahju suhtes väike. Tugevaim argument on, et neid omadusi on odav sisse kavandada ja laastav järelpaigaldada pärast katkestust, mis küsimuse sunnib.

## Antimustrid ja lõksud

- **Kleepuvad sessioonid ja eksemplarisisene olek.** Sessiooniolekut hoitakse serveris, mis takistab vaba horisontaalset skaleerimist ja eksemplaride turvalist asendamist.
- **Automaatskaleerimine mahuplaneerimisena.** Eeldatakse, et automaatskaleerimine neelab teadaoleva astmelise hoo, millele see on liiga aeglane reageerima.
- **Kuumalt töötamine ilma varuta.** Töötamine peaaegu 100% kasutusel, jättes piikide või rikete neelamiseks mitte midagi.
- **Optimeerimine ilma profileerimata.** Koodi häälestamine, mis pole pudelikael, samal ajal kui päris pudelikael jääb puutumata.
- **Saba eiramine.** Keskmise latentsuse raporteerimine, samal ajal kui p99 kasutajad kannatavad; keskmised peidavad mahus valu.
- **Testimata avariitaaste.** Avariitaaste plaan ja varukoopiad, mida pole kunagi harjutatud ja mis ebaõnnestuvad, kui neid vaja on.
- **Üksikrikkepunktid.** Üks koormusjaotaja, üks andmebaasi primaar, üks piirkond: ülemäärasuseta komponent, mis viib kõik alla.
- **Kaoseinseneeria ilma kaitsepiireteta.** Rikete süstimine ilma kahjustusulatuse kontrolli või katkestuslülitita, põhjustades täpselt selle katkestuse, mida kavatsesite ennetada.

## Küpsusmudel

- **Tase 1: algatamine.** Juhuslik ja reaktiivne. Üks eksemplar või vertikaalselt skaleeritud, olek hoitakse serveris. Koormustestimist, jõudlusbüdžette ega avariitaastet peale aeg-ajalt varukoopiate, millest keegi pole taastanud. Iga komponendi rike põhjustab täieliku katkestuse ja mastaabiprobleemid avastatakse tootmises.
- **Tase 2: arendamine.** Ilmuvad baaspraktikad, kuid need varieeruvad meeskonniti. Mõned teenused on horisontaalselt skaleeritud ja olekuta koormusjaotaja taga, mõnel neist on baasautomaatskaleerimine. Koormustestimine toimub enne suuri käivitusi, kuid mitte rutiinselt, ning varukoopiad on olemas, samas kui avariitaaste on dokumenteeritud, kuid harva harjutatud. Mida üks meeskond hästi teeb, seda teine pole veel alustanud.
- **Tase 3: standardimine.** Praktikad on dokumenteeritud ja jõustatud kogu organisatsioonis. Mahtu planeeritakse teadaolevateks hoogudeks varuga, jõudlusbüdžetid on CI-s jõustatud, nii et taandarengud kukutavad ehituse, ning vastupidavusmustrid (ajalõpud, piiratud korduskatsed, kaitselülitid, vaheseinad) pluss graatsiline halvenemine on vaikeväärtus. RTO ja RPO on määratletud süsteemi kaupa, ülemäärasuse tasemed on kriitilisuse järgi määratud ja avariitaaste tõrkesiiret testitakse regulaarselt meeskondade üle.
- **Tase 4: juhtimine.** Omadusi mõõdetakse ja juhitakse lähtetasemete suhtes. Meeskonnad jälgivad p95 ja p99 latentsust, veaeelarveid ning kasutust ja varu prognoosi suhtes ning annavad märku rikkumistest, mitte ei avasta neid käivitusel. Testitud tõrkesiirde aegu võrreldakse sihtmärgiks seatud RTO-ga ja RPO-ga, halvenemise ja koormuse hülgamise lävesid valideeritakse mõõdikutega ning väljalasete ja mahu käivitamise otsuseid juhivad andmed. Kui numbrid lähtetasemest triivivad, on lõhe nähtav ja omatud, mitte keskmiste taha peidetud.
- **Tase 5: orkestreerimine.** Skaleeritavust, jõudlust ja vastupidavust parandatakse pidevalt ja need on lõimitud kogu organisatsioonis. Aktiiv-aktiiv mitme piirkonna lahendust kasutatakse kõikjal, kus kriitilisus seda õigustab, kaoseinseneeria töötab pidevalt, sealhulgas tootmise harjutuspäevad, ja mahuprognoosimine toidab otse planeerimist ja hankeid. Vastupidavust valideeritakse pidevalt, taastamise eesmärgid täidetakse ja tõestatakse järjepidevalt ning arhitektuur kohandub koormusmustrite ja riskipildi nihkudes, olles seotud talitluspidevuse ja riskiplaneerimisega.

## Arutelumõtted

1. Millised teie teenused hoiavad ikka eksemplaril olekut ja mis takistab teil neid olekuta teha?
2. Mis on teie kriitilisima süsteemi RTO ja RPO, kes need seadis ja millal viimati tõestasite, et suudate neid täita?
3. Kas automaatskaleerimine tegelikult kaitseb teid suurima teadaoleva hoo vastu või toetute sellele, et see teeks midagi, mida ta ei suuda?
4. Kus on teie ülejäänud üksikrikkepunkt ja mis on plaan see eemaldada?
5. Kas mõõdate ja eelarvestate p99 latentsust või peidate end keskmiste taha?
6. Kas olete kunagi meelega tootmises komponendi rikki teinud? Kui mitte, siis kuidas teate, et teie vastupidavus toimib?

## Põhijäreldused

- Eristage jõudlust, skaleeritavust ja vastupidavust; suur süsteem vajab kõiki kolme, algusest peale sisse kavandatuna.
- Horisontaalne skaleerimine ja olekuta teenused on mastaabi, kättesaadavuse ja turvalise juurutamise alus.
- Ühendage automaatskaleerimine päris mahuplaneerimise ja varuga etteaimatavate ärikriitiliste hoogude jaoks.
- Juhtige jõudlust profileerimise ja koormustestimisega selgesõnaliste eelarvete vastu, keskendudes kriitilisele teele ja sabale.
- Ehitage vastupidavus ajalõppude, kaitselülitite, vaheseinte, graatsilise halvenemise ja ülemäärasusega ning valideerige see seejärel kaoseinseneeriaga.
- Seadke RTO ja RPO ärilisteks otsusteks, inseneerige avariitaaste sobima iga süsteemi kriitilisusega ja testige tõrkesiiret regulaarselt.

## Viited ja lisalugemine

- Martin Kleppmann, *Designing Data-Intensive Applications*
- Michael Nygard, *Release It!: Design and Deploy Production-Ready Software*
- Betsy Beyer jt (Google), *Site Reliability Engineering* ja *The Site Reliability Workbook*
- Casey Rosenthal ja Nora Jones, *Chaos Engineering*
- Brendan Gregg, *Systems Performance: Enterprise and the Cloud*
- John Allspaw, *The Art of Capacity Planning*
- Ilya Grigorik, *High Performance Browser Networking*
- Nassim Nicholas Taleb, *Antifragile*
