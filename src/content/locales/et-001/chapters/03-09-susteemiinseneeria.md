# 3.9 Süsteemiinseneeria

## Ülevaade ja motivatsioon

[Süsteemiinseneeria](https://en.wikipedia.org/wiki/Systems_engineering) on distsipliin, mis inseneerib tervet keerukat süsteemi otsast lõpuni, nii et kõik selle osad töötavad koos päris vajaduse rahuldamiseks. Osad hõlmavad palju rohkem kui tarkvara. Kaasaegne süsteem ühendab tavaliselt tarkvara, riistvara, inimesi, andmeid ja protsesse ning peab töötama segases päris maailmas. Süsteemiinseneeria hoiab kõik need joondatuna süsteemi kogu elu jooksul.

See erineb tarkvaraarhitektuurist. Tarkvaraarhitektuur (peatükk 3.1) otsustab, kuidas tarkvarakomponendid on struktureeritud ja kuidas nad omavahel räägivad. Süsteemiinseneeria asub ühe taseme võrra kõrgemal. See küsib, mida süsteem tervikuna peab tegema, kuidas tarkvara, riistvara ja inimestest käitajad tööd jagavad ning kuidas te tõestate, et valmis asi töötab. Selle kutsealane kodu on [INCOSE](https://en.wikipedia.org/wiki/International_Council_on_Systems_Engineering), International Council on Systems Engineering, ja selle ankurstandard on [ISO/IEC/IEEE 15288](https://en.wikipedia.org/wiki/ISO/IEC_15288), mis määratleb süsteemi elu protsessid.

See loeb suurte ettevõtte ja riigi programmide jaoks, sest nende süsteemid on suured, pikaealised ning turvakriitilised või missioonikriitilised. Kaitseplatvorm, lennuliikluse süsteem või satelliidirühm segab eritellimusriistvara, kolmanda osapoole osi, sardtarkvara ja pilvetarkvara ning inimestest käitajaid ning ükski üksik meeskond ei suuda tervikut peas hoida. Sageli ehitate ka [süsteemide süsteemi](https://en.wikipedia.org/wiki/System_of_systems): paljusid sõltumatuid süsteeme, millest igaüks on omaette kasulik ja mis peavad koostööd tegema suurema võimekuse tarnimiseks.

See peatükk seondub tarkvaranõuetega (peatükk 2.8), arhitektuuri alustega (peatükk 3.1), tarkvaramudelite ja meetoditega (peatükk 2.12), koostalitlusvõime ja avatud standarditega (peatükk 3.8) ning projektijuhtimisega (peatükk 10.6).

## Põhiprintsiibid

- **Inseneerige tervikut, mitte osi.** Süsteem õnnestub või ebaõnnestub tervikuna, seega ühe alamsüsteemi isoleeritud optimeerimine võib terviku halvemaks muuta.
- **Järgige elutsüklit.** Süsteemil on elu esimesest kontseptsioonist lõpliku pensionile saatmiseni. Planeerige kõike, mitte ainult ehitust.
- **Jälitage iga nõuet.** Iga vajadus peaks viima nõudeni, kavandielemendini ja testini. Kui te ei saa seda jälitada, ei saa te seda tõestada.
- **Hallake liideseid sihipäraselt.** Enamik rikkeid juhtub osade vahelistel piiridel, seega väärivad liidesed selgesõnalist omandit ja kontrolli.
- **Verifitseerige ja valideerige eraldi.** Asja õigesti ehitamine (verifitseerimine) ja õige asja ehitamine (valideerimine) on erinevad küsimused ning vajate mõlemat vastust.
- **Oodake esilekerkivat käitumist.** Osade kombineerimine loob käitumise, mida ükski üksik osa ei näita. Osa sellest on mõte ja osa on ebameeldiv üllatus.
- **Inseneerige riistvara ja tarkvara koos.** Kui mõlemad on eritellimuslikud, piirab otsus ühes teist, seega planeerige need koos.

## Soovitused

### Hallake süsteemi kogu elutsüklit

Käsitlege süsteemi kui tervet elu omavat ja planeerige iga etapp. Levinud elutsükkel kulgeb: **kontseptsioon** (vajaduse mõistmine ja variantide uurimine), **nõuded** (täpselt öelda, mida süsteem peab tegema), **kavand** (arhitektuuri ja osade otsustamine), **lõiming** (osade kokku toomine), **verifitseerimine ja valideerimine** (tõestamine, et see töötab ja on õige süsteem), **käitamine** (selle käitamine ja hooldamine) ning **pensionile saatmine** (selle ohutu kasutusest kõrvaldamine, sealhulgas andmed ja kõrvaldamine). ISO/IEC/IEEE 15288 annab teile selleks protsessiraamistiku. Etapid ei pea olema jäik koskmudel; saate iteratsioone teha, prototüüpe luua ja juurdekasve tarnida. Mõte on, et käsitlete teadlikult iga etappi, sealhulgas kalleid hilisemaid, mida varajased plaanid sageli eiravad.

### Jäädvustage sidusrühmade vajadused ja jaotage nõuded jälgitavusega

Alustage inimestest, kellele süsteem korda läheb: kasutajad, käitajad, omanikud, reguleerijad ja avalikkus. Koguge nende **vajadused** lihtsas keeles, seejärel muutke need vajadused inseneeritud **nõueteks**, mis on konkreetsed ja testitavad (vt peatükk 2.8). Järgmiseks tuleb **nõuete jaotamine**: iga süsteemitaseme nõude määramine konkreetsele alamsüsteemile, et teaksite, milline osa vastutab selle täitmise eest. Pidage **[jälgitavuse](https://en.wikipedia.org/wiki/Requirements_traceability) maatriksit**, elavat kirjet, mis seob iga vajaduse selle nõudega, seda rahuldava kavandielemendiga ja seda verifitseeriva testiga. See laseb teil igal hetkel tõestada, et iga vajadus on kaetud ja iga osa on olemas põhjusega.

### Hallake liideseid selgesõnaliselt

Liidesed on kohad, kus osad kohtuvad ja kus süsteemid kõige sagedamini katki lähevad. Liides võib olla füüsiline ühendus, võrguprotokoll, andmevorming või inimprotseduur. Iga liidese jaoks kirjutage **liidese kontrolldokument** (ICD): kokkulepitud spetsifikatsioon, kuidas täpselt kaks osa ühenduvad ja teavet vahetavad. Andke igale liidesele selge omanik kummalgi poolel. Jagatud avaldatud spetsifikatsioonidele toetumine, mitte ühekordsetele ühendajatele, teeb lõimimise palju lihtsamaks, mis on peatüki 3.8 koostalitlusvõime argument. Külmutage liidesed vara, kus saate, sest hiline muudatus laineb igasse osasse, mis seda puudutab.

### Lõimige ning seejärel verifitseerige ja valideerige

**Süsteemi lõiming** ühendab alamsüsteemid töötavaks tervikuks, tavaliselt etappide kaupa, mitte korraga, et leiate probleemid, kui need on veel väikesed. Pärast lõimimist tuleb **[verifitseerimine ja valideerimine](https://en.wikipedia.org/wiki/Verification_and_validation)** (V&V), kaks eraldi kontrolli. **Verifitseerimine** küsib: kas ehitasime süsteemi õigesti, st kas see vastab oma määratletud nõuetele? Verifitseerite ülevaatuse, analüüsi, demonstratsiooni ja testiga. **Valideerimine** küsib: kas ehitasime õige süsteemi, st kas see vastab sidusrühmade päris vajadustele päris kasutuses? Süsteem võib läbida verifitseerimise (see vastab spetsifikatsioonile), kuid kukkuda valideerimisel (spetsifikatsioon oli vale). Planeerige mõlemad vara ja kirjutage nõuded ning liidesed nii, et neid saab üldse verifitseerida.

### Võtke kasutusele mudelipõhine süsteemiinseneeria

Traditsiooniline süsteemiinseneeria tootis dokumendimägesid, mis triivisid sünkroonist välja. **[Mudelipõhine süsteemiinseneeria](https://en.wikipedia.org/wiki/Model-based_systems_engineering)** (MBSE) asendab selle hunniku ühe jagatud formaalse süsteemimudeliga, millest genereeritakse vaated ja aruanded. Levinud modelleerimiskeel on **[SysML](https://en.wikipedia.org/wiki/Systems_Modeling_Language)** (Systems Modelling Language), graafiline keel süsteemi nõuete, struktuuri, käitumise ja piirangute kirjeldamiseks. Kuna kõik elab ühes ühendatud mudelis, uuendab muudatus kõikjal ja jälgitavusest saab päring, mitte käsitsi jälitus. MBSE seondub peatüki 2.12 modelleerimisideedega. Võtke see kasutusele järk-järgult, alustades kõrgeima riskiga osadest, kus jagatud mudel tasub end kiiremini ära.

### Rakendage süsteemset mõtlemist esilekerkiva käitumise puhul

Harjutage [süsteemset mõtlemist](https://en.wikipedia.org/wiki/Systems_thinking): arutlege terviku ja osade vaheliste seoste üle, mitte ainult osade üle ükshaaval. Nii näete ette **[esilekerkivat käitumist](https://en.wikipedia.org/wiki/Emergence)**: omadusi, mis ilmnevad ainult osade kombineerimisel ja mida ükski üksik osa ei näita. Hea esilekerkimine on sageli süsteemi eesmärk (droonide parv katab ala, mida ükski drooon üksi ei suudaks). Halb esilekerkimine on üllatusrike (kaks ohutut alamsüsteemi suhtlevad ohtliku oleku tekitamiseks). Te ei saa esilekerkimist välja testida süsteemist, mida pole kunagi modelleerinud, seega kasutage simulatsiooni ja struktureeritud ohuanalüüsi selle leidmiseks enne käitamist.

### Inseneerige riistvara ja tarkvara koos

Kui süsteem sisaldab eritellimusriistvara, inseneerige riistvara ja tarkvara koos, tava, mida nimetatakse **[riistvara/tarkvara ühiskavandamiseks](https://en.wikipedia.org/wiki/Hardware/software_co-design)**. Otsused seovad üksteist: riistvara seab ajastuse, mälu ja võimsuse piirid, mille sees tarkvara peab elama, ning tarkvara vajadused kujundavad, mida riistvara peab pakkuma. Pikad riistvara tarneajad juhivad ka ajakava. Otsustage vara, millised funktsioonid elavad riistvaras ja millised tarkvaras, ning vaadake see jaotus uuesti üle, kui piirangud ilmnevad.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused / kulu |
|---|---|---|
| Täielik süsteemiinseneeria rangus | Vähem hilisi üllatusi, tugev jälgitavus, ohutum ja auditeeritav | Suur algne kulu, aeglasem algus, raske protsess |
| Kerge / ainult tarkvara lähenemine | Kiire, odav, paindlik väikese ulatuse jaoks | Laguneb suurtel mitme distsipliiniga süsteemidel, jätab liidesed ja esilekerkimise märkamata |
| Mudelipõhine (MBSE) | Üks tõeallikas, lihtne jälgitavus, järjepidevad vaated | Tööriistade ja koolituse kulu, kultuurimuutus, õppimiskõver |
| Dokumendipõhine süsteemiinseneeria | Tuttav, väike tööriistakulu, lihtne jagada | Dokumendid triivivad sünkroonist välja, jälgitavus on käsitsi ja veaohtlik |

Keskne kompromiss on rangus versus kiirus. Täielik süsteemiinseneeria nihutab vaeva ette kontseptsiooni, nõuete ja liidesetöö peale. See vaev tasub end mitmekordselt ära suurtel pikaealistel turvakriitilistel süsteemidel, kus käitamises leitud defekt võib maksta tuhandeid kordi rohkem kui sama defekt nõuetes leituna. Väikese lühiealise ainult tarkvara toote puhul on see rangus liiast. Sobitage protsessi kaal süsteemi suuruse, eluea ja riskiga. Rikkerežiim on ühekordse projekti harjumuste rakendamine süsteemile, mis töötab kolmkümmend aastat ja kannab päris maailma riski.

## Küsimused meeskonnaga arutamiseks

1. **Kus olete ehitanud täpselt seda, mida spetsifikatsioon nõudis, ja ikka tarninud vale süsteemi ning mis oleks selle tabanud?** Verifitseerimine (kas ehitasime õigesti) ja valideerimine (kas ehitasime õige asja) vastavad erinevatele küsimustele ning süsteem võib läbida iga verifitseerimistesti, kukkudes valideerimisel, sest spetsifikatsioon ise oli vale. Suurtes programmides kukuvad need kaks kokku „testimiseks“, nii et keegi ei valideeri päris käitaja vajaduse vastu enne hilja, kui parandus maksab tuhandeid kordi rohkem kui nõude muudatus. Tooge varasem näide, kus tarnitud süsteem vastas oma nõuetele, kuid jättis tegeliku vajaduse märkamata, ning küsige, milline valideerimistegevus (simulatsioon päris käitajatega, varajane prototüüp väljal) oleks selle varem esile toonud. Planeerige mõlemad kontrollid algusest peale ja kirjutage nõuded ning liidesed nii, et neid saab üldse verifitseerida. Vahetegemine otsustab, kuhu kulutate napi ülevaatusvaeva.

2. **Kuidas otsite halba esilekerkivat käitumist enne süsteemi käitamist, mitte pärast?** Ohutute alamsüsteemide kombineerimine võib luua ohtlikke olekuid, mida ükski üksik osa ei näita, ja esilekerkimist ei saa välja testida süsteemist, mida pole modelleeritud. Turvakriitilise või missioonikriitilise programmi puhul on üllatav koostoime see, mis vigastab kedagi või ebaõnnestub missioonil, seega tuleb see leida enne elavat käitamist. Tooge oma lähenemine terviku modelleerimisele (simulatsioon, struktureeritud ohuanalüüs, SysML mudel, mis jäädvustab koostoimeid) ja küsige, milliseid alamsüsteemidevahelisi käitumisi olete tegelikult uurinud versus eemale eeldanud. Hea esilekerkimine on sageli süsteemi eesmärk ja väärt kavandamist selle poole; halb esilekerkimine on rike, mille vastu peate inseneerima. Kui teie ainus lõimimisstrateegia on osad kokku ühendada ja vaadata, mis juhtub, planeerite esilekerkimist avastada tootmises.

3. **Millal tuleb pika tarneajaga riistvaraotsused külmutada ja kuidas see tähtaeg teie tarkvara ajakava juhib?** Kui süsteem sisaldab eritellimusriistvara, tuleb need kaks koos inseneerida: kiip seab ajastuse, mälu ja võimsuse lagede, mille sees tarkvara elab, ning riistvara tarneajad domineerivad sageli kogu ajakava. Meeskonnad, kes käsitlevad tarkvara eraldatavana, optimeerivad kohapeal ja põrkuvad siis lõimimisel riistvarapiirangutega, kaotades kuid. Tooge riistvara tarneajad ja kuupäev, milleks tuleb riistvara/tarkvara funktsioonide jaotus otsustada, ning vaadake see jaotus uuesti üle, kui piirangud ilmnevad, mitte ärge külmutage seda pimesi. Mida varem otsustate, millised funktsioonid elavad ränis ja millised tarkvaras, seda vähem kalleid pöördeid te kohtate. Nende kahe vahelised liidesed väärivad liidese kontrolldokumenti ja omanikku kummalgi poolel, sest hiline muudatus seal laineb läbi kõige, mis seda puudutab.

4. **Kas suudate jälitada ühe sidusrühma vajaduse nõudeni, kavandielemendini ja seda tõestava testini ning kes selle sideme elus hoiab?** Jälgitavus on see, mis laseb teil igal hetkel näidata, et iga vajadus on kaetud ja iga osa on olemas põhjusega, kuid suures programmis mädaneb maatriks hetkel, kui keegi seda ei oma. Vastupull on päris: insenerid kogevad jälgitavust bürokraatliku üldkuluna ja käsitsi hooldatud maatriks triivib vananenuks kiiremini, kui kavand muutub. Tooge üks tõeline lõng praegusest programmist ja proovige seda ruumis otsast lõpuni läbi käia, nimetatud sidusrühma vajadusest eraldatud nõudeni, seda rahuldava alamsüsteemi ja kavandielemendini, verifitseerimistestini, ning märkige, kus ahel katkeb. Otsustage, kes maatriksit omab ja kas see peaks elama mudelis, kus jälgitavus on päring, mitte käsitsi jälitus. Ettevõtte ja riigi programmide puhul on maatriks ka auditiartefakt, mida reguleerijad ja hankeasutused nõuavad, seega katkenud ahel teeb rohkem kui aeglustab inseneeriat; see võib seisata sertifitseerimise või makse.

5. **Kas mudelipõhine lähenemine on teile oma tööriista- ja kultuurikulu väärt või muutuks see kalliks riiuliraamatuks?** Dokumendipõhine süsteemiinseneeria on tuttav ja odav tööriistadega varustada, kuid selle dokumendid triivivad sünkroonist välja ja jälgitavus on käsitsi ning veaohtlik; MBSE asendab hunniku ühe ühendatud mudeliga, tööriistade, koolituse ja päris kultuurimuutuse hinnaga. Mõlemad äärmused on kallid: jätke MBSE suurelt mitme distsipliiniga programmilt vahele ja maksate lõimimisüllatustega, võtke see kasutusele ilma distsipliinita mudelit ajakohasena hoida ja see mädaneb riiuliraamatuks, mis on halvem kui mudelita. Tooge aus lugemine oma tööriistade küpsusest, kes meeskonnas suudab tegelikult SysML mudelit koostada ja hooldada ning milline üks kõrge riskiga alamsüsteem võiks lähenemist pilootida, kus jagatud mudel tasub end kiiremini ära. Otsustage järk-järgult, mitte kehtestage kogu organisatsioonile korraga. Paljude tarnijatega suure ettevõtte või riigi programmi puhul kaaluge, kas jagatud mudel on ainus realistlik viis hoida nõuded, liidesed ja testid järjepidevana üle töövõtjate, kes muidu vahetavad aegunud dokumente.

6. **Kas teie elutsükli plaan rahastab tõsiselt käitamist ja pensionile saatmist või peatub see vaikselt käivitusel?** Etapid, mis domineerivad pikaealise süsteemi omamise kogukulu üle, selle käitamine aastakümneid ja ohutu kasutusest kõrvaldamine, on need, mida varajased plaanid rutiinselt eiravad, sest surve on alati tarnida. Vastukaal on, et raha ja tähelepanu on kõige napimad täpselt siis, kui need hilisemad etapid tunduvad kõige kaugemad, nii et käitamine, hooldus, andmete migratsioon ja kõrvaldamine lükatakse edasi, kuni neist saab kallis riskantne rapsimine. Tooge praegune elutsükli plaan ja kontrollige, kas see nimetab käitamise ja pensionile saatmise jaoks omanikke, eelarveid ja väljumiskriteeriume või käsitleb see käivitust finišijoonena. Küsige, mis juhtub andmete ja riistvaraga eluea lõpus ja kes maksab vahepealsete aastate hoolduse eest. Ettevõtte ja riigi süsteemide puhul, mis peavad töötama kakskümmend või kolmkümmend aastat ja siis avaliku kontrolli all pensionile jääma, võib planeerimata kasutusest kõrvaldamine rikkuda regulatiivseid, keskkonna- või kirjete säilitamise kohustusi, seega kuulub pensionile saatmine plaani ja eelarvesse esimesest kontseptsiooniülevaatusest.

## Sektori vaade

**Idufirma.** Pisike meeskond ei saa käitada ametlikku süsteemiinseneeria programmi ja ei peaks proovima, kuid see võib ikka käsitleda püsivara, rakendust ja pilve ühe süsteemina, mitte kolme eraldi projektina. Kirjutage üks lühike liidesedokument, mis kinnitab, kuidas osad räägivad, pidage lihtsat tabelit, mis seob iga kliendi vajaduse seda rahuldava osaga, ja jätke raske protsess vahele. Teie napim ressurss on inseneride tähelepanu, seega kulutage jälgitavusvaeva ainult seal, kus vale eeldus piiril rikuks vaikselt toote väljal.

**Väikeettevõte.** Ilma pühendunud süsteemiinseneri ja kitsa eelarvega toetuge avaldatud standarditele ja ostetud alamsüsteemidele, mitte eritellimuslikule lõimimisele, mida peate ise kavandama ja verifitseerima. Eelistage tarnijaid, kes avavad selged liidese spetsifikatsioonid, et osad sobiksid ilma kohandatud ühendajata, mida peate igaveseks omama. Raamistage ostmise-versus-ehitamise valik selle ümber, milliseid liideseid saate toote eluea jooksul realistlikult kontrollida ja verifitseerida, ning ostke ülejäänu.

**Suurettevõte.** Mahus on probleem järjepidevus paljude meeskondade ja tarnijate vahel: ISO/IEC/IEEE 15288-ga joondatud ühine elutsükli protsess, liidese kontrolldokument ja nimetatud omanik iga tarnijapiiri jaoks ning otsast lõpuni jälgitavus, et ühe komponendi muudatus ei käivitaks programmiülest rapsimist. Investeerige MBSE-sse seal, kus jagatud mudel hoiab nõuded, liidesed ja testid joondatuna üle töövõtjate. Valitsege protsessi nii, et verifitseerimine ja valideerimine jäävad eraldi ning iga nõue on jaotatud vastutavale osale.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad iga valiku. Täpsustage lepingus süsteemiinseneeria protsess, jälgitavus ja V&V tõendid, nõudke tarnijatelt liidese kontrolldokumentide ja elutsükli artefaktide tarnimist, mida saate auditeerida, ning reserveerige turvalisuse ja missiooni valideerimine sõltumatule ülevaatusele päris käitajatega enne mis tahes elavat üleminekut. Planeerige ja rahastage käitamist ja pensionile saatmist selgesõnaliselt, sest avalik programm vastutab kogu elutsükli eest, sealhulgas ohutu kasutusest kõrvaldamise ja kirjete säilitamise eest.

## Näited

**Idufirma.** Nelja inimesega riistvara-idufirma, mis ehitab ühendatud andurit, ei saa endale lubada ametlikku süsteemiinseneeria programmi, kuid käsitleb ikka toodet ühe püsivara, mobiilirakenduse ja pilve taustasüsteemi süsteemina, mitte kolme eraldi projektina. Nad kirjutavad ühe lühikese liidesedokumendi, mis kinnitab, kuidas seade, rakendus ja server räägivad (sõnumivormingud, ühikud, veakoodid), ning peavad lihtsat tabelit, mis seob iga kliendi vajaduse seda rahuldava osaga. Kui odavam anduri kiip sunnib püsivara muutma, näitab see jagatud liides kohe, mida rakendus ja taustasüsteem peavad kohandama, nii et komponendivahetus ei riku toodet vaikselt väljal.

**Suurettevõte.** Ülemaailmne autotootja ehitab uut elektrisõiduki platvormi: tarkvara (akuhaldus, juhiabi, infoviide), riistvara (mootorid, andurid, kiibid) ja inimfaktorite süsteemi, pluss paljusid tarnijaid, kes igaüks tarnib alamsüsteeme. Ettevõte käitab süsteemiinseneeria programmi. Sidusrühmade vajadused toidavad jaotatud nõudeid, igal tarnijaliidesel on liidese kontrolldokument ja SysML mudel seob nõuded kavandi ja testidega. Kui akuelemendi tarnija komponenti muudab, näitab jälgitavusmudel täpselt, millised nõuded, liidesed ja testid on mõjutatud, nii et muudatus on piiratud, selle asemel et käivitada programmiülest rapsimist.

**Riigisektor.** Riiklik lennuteenindusamet moderniseerib oma lennuliikluse korralduse süsteemi, turvakriitilist süsteemide süsteemi, mis hõlmab radareid, lennujuhi töökohti, sidet ja tarkvara ning töötab ööpäevaringselt. Programm järgib ISO/IEC/IEEE 15288 kogu elutsüklis. Verifitseerimine tõestab, et iga alamsüsteem vastab oma spetsifikatsioonile, ja valideerimine simulatsiooniga päris lennujuhtidega tõestab, et lõimitud süsteem toetab ohutut tegevust, enne kui miski elav liiklus sellest sõltub. Range V&V laseb ametil minna üle etappide kaupa, tagasiteega igal sammul, sest siin on testimata esilekerkiv rike avaliku ohutuse sündmus.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Motivatsioon on, et defektid muutuvad eksponentsiaalselt kallimaks, mida hiljem te need leiate. Nõuete etapis tabatud nõuete viga maksab parandamine peaaegu mitte midagi. Sama viga käitamises tabatuna võib maksta tuhandeid kordi rohkem ja turvakriitilise süsteemi puhul võib see maksta elusid, tagasikutsumisi või ebaõnnestunud missiooni. Süsteemiinseneeria nihutab defektide avastamise odavatesse varajastesse etappidesse.

**Investeeringutasuvuse** (ROI, saadud väärtus võrreldes kulutatud kuluga) puhul on tasu välditud ümbertegemine, vähem lõimimisrikkeid ja programmid, mis täidavad ajakava ja eelarve, mitte ei ületa neid. Suurte programmide tööstusuuringud leiavad korduvalt, et tugev süsteemiinseneeria vaev korreleerub väiksemate ületamistega. **Omamise kogukulu** (TCO, süsteemi ehitamise, käitamise ja pensionile saatmise täielik eluaegne kulu) puhul arvestab süsteemiinseneeria käitamise ja pensionile saatmise etappidega, mis domineerivad pikaajalist kulu, kuid mida juhuslikud projektid eiravad. Hooldatavuse, liideste ja kõrvaldamise kavandamine algusest peale vähendab aastakümnete kulu, mille süsteem teenistuses veedab. Vt projektijuhtimine (peatükk 10.6).

## Antimustrid ja lõksud

- **Suur eelkavandamine ilma iteratsioonita.** Elutsükli käsitlemine jäiga ühesuunalise koskmudelina, nii et saate teada nõuete olemise vale alles pärast kõige ehitamist.
- **Nõuded ilma jälgitavuseta.** Hunnik nõudeid, mida keegi ei seo kavandi ega testidega, nii et te ei saa tõestada katvust ega õigustada ühtki osa.
- **Liideste eiramine.** Eeldamine, et alamsüsteemid lihtsalt sobivad kokku, ja seejärel kuude kaotamine lõimimisel piirimittevastavuste peale, mida keegi ei omanud.
- **Verifitseerimine ilma valideerimiseta.** Tõestamine, et süsteem vastab oma spetsifikatsioonile, kunagi kontrollimata, kas spetsifikatsioon vastas päris vajadustele, ja vale süsteemi tarnimine.
- **Tarkvara käsitlemine eraldi.** Tarkvarameeskonnad optimeerivad kohapeal, eirates riistvarapiiranguid, ajastust ja inimestest käitajaid.
- **MBSE riiuliraamatuna.** Mudeli ehitamine ühe korra ja seejärel sünkroonist väljamädanema laskmine, nii et see on halvem kui mudelita.
- **Pensionile saatmise planeerimise vahelejätmine.** Kasutusest kõrvaldamise, andmete migratsiooni või kõrvaldamise plaani puudumine, nii et eluea lõpust saab kallis riskantne rapsimine.

## Küpsusmudel

**Tase 1: algatamine.** Süsteemiinseneeria on juhuslik ja reaktiivne. Nõuded elavad hajutatud dokumentides, liidesed avastatakse lõimimisel ja verifitseerimine on see testimine, mis juhtub tehtud saama. Suured programmid ületavad regulaarselt mõõtu ja üllatavad meeskonda hilja.

**Tase 2: arendamine.** Põhipraktikad eksisteerivad suurtes programmides. Nõuded on jäädvustatud ja lähtejoonena fikseeritud, võtmeliidestel on kontrolldokumendid ja on verifitseerimisplaan. Praktika on meeskondade vahel ebajärjekindel ja sõltub üksikisikutest, mitte ühisest meetodist.

**Tase 3: standardimine.** Süsteemiinseneeria on dokumenteeritud organisatsiooniülene distsipliin, mis on joondatud ISO/IEC/IEEE 15288-ga ja jõustatud meeskondade üle. Kogu elutsüklit planeeritakse, jälgitavust hoitakse otsast lõpuni, liideseid kontrollitakse ametlikult ning verifitseerimine ja valideerimine on eraldi ja planeeritud. MBSE-d kasutatakse keerukates programmides.

**Tase 4: juhtimine.** Süsteemiinseneeriat mõõdetakse ja juhitakse andmetega. Organisatsioon jälgib mõõdikuid lähtetasemete suhtes: nõuete muutlikkus ja jälgitavuse katvus, lõimimisel leitud liidesedefektid, verifitseerimise ja valideerimise läbimismäärad ning defektide leke elutsükli etapi kaupa (kui palju defekte pääseb igast etapist, et neid hiljem kõrgema kuluga tabada). Ülevaatused juhivad programme nende numbrite järgi ja lävendid käivitavad parandava tegevuse, mitte tagantjärele tulekahjude kustutamise.

**Tase 5: orkestreerimine.** Süsteemiinseneeriat parandatakse pidevalt ja see on lõimitud kogu organisatsioonis. Elav MBSE mudel on ainus tõeallikas, jälgitavus on automatiseeritud, simulatsioon ennustab esilekerkivat käitumist enne ehitust ja varasemate programmide mõõdikud toidavad järgmist. Riistvara ja tarkvara inseneeritakse koos iseenesestmõistetavalt ning protsess kohandub programmide, tarnijate ja riskide nihkudes.

## Arutelumõtted

- Kus asub piir süsteemiinseneeria ja tarkvaraarhitektuuri vahel teie organisatsioonis ja kes omab nende vahelist ruumi?
- Kas suudate oma suurimas programmis jälitada ühe sidusrühma vajaduse kogu tee seda verifitseeriva testini? Kui ei, mis oleks selleks vaja?
- Millised teie hiljutistest rikketest juhtusid liideses ja kes seda omas?
- Kas MBSE tasuks end teile ära või muutuks see teie kultuuri ja tööriistade juures kalliks riiuliraamatuks?
- Kas teie elutsükli plaan käsitleb tõsiselt käitamist ja pensionile saatmist või peatub see vaikselt käivitusel?

## Põhijäreldused

- Süsteemiinseneeria inseneerib kogu süsteemi (tarkvara, riistvara, inimesed ja protsessid) otsast lõpuni ning erineb tarkvaraarhitektuurist.
- Planeerige kogu elutsükkel, kontseptsioonist läbi nõuete, kavandi, lõimimise, V&V, käitamise ja pensionile saatmise.
- Jälitage iga vajadust nõudeni, kavandielemendini ja testini ning jaotage iga nõue vastutavale osale.
- Hallake liideseid selgesõnaliselt selge omandi ja kontrolldokumentidega, sest piirid on kohad, kus süsteemid katki lähevad.
- Verifitseerimine (ehitasime õigesti) ja valideerimine (ehitasime õige asja) on erinevad kontrollid ning vajate mõlemat.
- Kasutage MBSE-d ja SysML-i ühe ühendatud tõeallika jaoks ning süsteemset mõtlemist esilekerkiva käitumise ettenägemiseks.
- Sobitage protsessi kaal süsteemi suuruse, eluea ja riskiga.

## Viited ja lisalugemine

- INCOSE, *INCOSE Systems Engineering Handbook: A Guide for System Life Cycle Processes and Activities*
- ISO/IEC/IEEE 15288, *Systems and Software Engineering: System Life Cycle Processes*
- ISO/IEC/IEEE 29148, *Systems and Software Engineering: Requirements Engineering*
- Sanford Friedenthal, Alan Moore ja Rick Steiner, *A Practical Guide to SysML: The Systems Modelling Language*
- NASA, *NASA Systems Engineering Handbook* (NASA/SP-2016-6105)
- Andrew P. Sage ja William B. Rouse, *Handbook of Systems Engineering and Management*
- Dennis M. Buede ja William D. Miller, *The Engineering Design of Systems: Models and Methods*
- Donella H. Meadows, *Thinking in Systems: A Primer*
- Eberhardt Rechtin ja Mark W. Maier, *The Art of Systems Architecting*
- U.S. Department of Defence, *Defence Acquisition Guidebook* (süsteemiinseneeria juhised)
