# 4.3 Taristu ja pilveturve

## Ülevaade ja motivatsioon

Rakendused töötavad taristul ja tänapäeval on see taristu suures osas pilvepõhine, tarkvaradefineeritud ja pidevalt muutuv. Üksik insener saab nüüd ühe käsuga ette valmistada andmebaasi, avada võrgutee või anda loa, mastaabis ja kiirusega, mida traditsiooniline muudatuste kontroll iial ette ei näinud. See võime on täpselt põhjus, miks valekonfiguratsioon, mitte eksootilised ärakasutused, on pilverikkumiste peamine põhjus. Kogemata avalikuks jäänud salvestusämber või liiga lai juurdepääsurool võib paljastada terve organisatsiooni andmed sekunditega.

Suurte ettevõtete jaoks hõlmab pilvetaristu mitut pakkujat, tuhandeid kontosid ning hallatud teenuste, konteinerite ja serverivabade funktsioonide segu. Ründepind ei ole staatiline perimeeter. See on elav laialivalguv ressursside ja identiteetide kogum. Riigi jaoks kohtub sama keerukus rangete volitusrežiimide, andmete asukoha mandaatide ja klassifikatsioonipiiridega, mis kujundavad iga arhitektuurivaliku. Mõlemas on identiteedikiht muutunud uueks perimeetriks: kes saab mida teha, millise ressursiga, millistel tingimustel.

See peatükk käsitleb, kuidas seda alust turvata: [identiteedi- ja juurdepääsuhaldus](https://en.wikipedia.org/wiki/Identity_management) (IAM), [võrgu segmenteerimine](https://en.wikipedia.org/wiki/Network_segmentation), [krüpteerimine](https://en.wikipedia.org/wiki/Encryption) ja [võtmehaldus](https://en.wikipedia.org/wiki/Key_management), konteinerite ja [serverivabade](https://en.wikipedia.org/wiki/Serverless_computing) töökoormuste turve ning pidev hoiaku haldus, mis hoiab kiiresti liikuva pilvevara ohtu triivimast.

## Põhiprintsiibid

- **Identiteet on perimeeter.** Juurdepääsuotsused sõltuvad tugevast identiteedist ja peenest autoriseerimisest, mitte võrgu asukohast.
- **Vähimad õigused, alati.** Iga identiteet, inim- või masin-, saab minimaalsed vajalikud õigused ega enamat.
- **Segmenteerige tõkestamiseks.** Jagage võrgud ja töökoormused nii, et ühe piirkonna kompromiteerimine ei saa vabalt levida.
- **Krüpteerige kõikjal.** Kaitske andmeid ülekandel ja puhkeolekus vaikimisi, hästi hallatud võtmetega.
- **Muutumatu ja deklaratiivne.** Määratlege taristu koodina (IaC), juurutage muutumatult ja käsitlege triivi defektina.
- **Pidev verifitseerimine.** Hoiak ei ole ühekordne audit; skannige ja jõustage pidevalt.
- **Turvaline vaikekonfiguratsioon.** Iga ressursi vaikeolek peaks olema lukustatud, mitte avatud.

## Soovitused

### Kavandage identiteedi- ja juurdepääsuhaldus teadlikult

IAM on pilveturbe kõige olulisem osa ja kõige sagedamini valesti hallatud.

- Kasutage **[rollipõhist juurdepääsukontrolli](https://en.wikipedia.org/wiki/Role-based_access_control) (RBAC)** õiguste andmiseks ametifunktsiooni järgi ja **[atribuudipõhist juurdepääsukontrolli](https://en.wikipedia.org/wiki/Attribute-based_access_control) (ABAC)** seal, kus on vaja peenemaid kontekstiteadlikke otsuseid (siltide, keskkonna, andmeklassifikatsiooni või aja põhjal).
- Kaotage pikaealised staatilised mandaadid lühiealiste automaatselt väljastatud tokenite ja töökoormuse identiteedi föderatsiooni kasuks.
- Jõustage [MFA](https://en.wikipedia.org/wiki/Multi-factor_authentication) (mitmefaktoriline autentimine) kogu inimjuurdepääsul ja nõudke tugevat autentimist privilegeeritud tegevuste jaoks.
- Rakendage vähimaid õigusi rangelt: alustage nullist ja lisage õigusi teadlikult. Vaadake korrapäraselt üle ja kärpige kasutamata õigused; juurdepääs kipub kuhjuma.
- Eraldage kohustused, et ükski üksik identiteet ei saaks tundlikke muudatusi nii teha kui ka kinnitada.
- Kasutage pühendatud kontosid või projekte, et luua kõvad piirid keskkondade (tootmine, lavastus, arendus) ja äriüksuste vahel.

### Segmenteerige võrgud ja mikrosegmenteerige töökoormused

Lamedad võrgud lasevad ründajatel, kui nad on sees, külgsuunas ringi liikuda. Jagage ja tõkestage.

- Segmenteerige võrgutasemel kihtideks ja tsoonideks, lubades ainult liiklust, mida iga kiht seaduspäraselt vajab.
- Rakendage **mikrosegmenteerimist**, et üksikud töökoormused suhtleksid ainult konkreetsete kaaslastega, keda nad vajavad, jõustatud identiteeditundliku poliitikaga, mitte laiade alamvõrgureeglitega.
- Keelake vaikimisi ida-lääne liiklus; nõudke selgesõnalisi lubamisreegleid.
- Paigutage tundlikud andmehoidlad privaatsetesse alamvõrkudesse ilma otsese interneti kokkupuuteta, ligipääsetavatena ainult kontrollitud teede kaudu.
- Kasutage hallatud teenustega privaatset ühenduvust, selle asemel et marsruutida üle avaliku interneti, kus võimalik.

### Krüpteerige andmeid ja hallake võtmeid õigesti

Krüpteerimine on alati nii tugev kui selle taga olev võtmehaldus.

- Krüpteerige **ülekandel** kehtiva [TLS-iga](https://en.wikipedia.org/wiki/Transport_Layer_Security) (Transport Layer Security) kõikjal, sealhulgas sisemisel teenustevahelisel liiklusel.
- Krüpteerige **puhkeolekus** vaikimisi kogu salvestus, andmebaasid ja varukoopiad.
- Hallake võtmeid **võtmehaldusteenusega (KMS)** ning kasutage kõrgeima kindlustunde võtmete ja regulatiivsete nõuete jaoks **[riistvaralist turbemoodulit](https://en.wikipedia.org/wiki/Hardware_security_module) (HSM)**.
- Pöörake võtmeid ajakava järgi ja toetage kiiret pööramist kahtlustatava kompromiteerimise korral.
- Kontrollige ja auditeerige, kes võib võtmeid kasutada ja hallata, eraldi sellest, kes pääseb ligi andmetele, nii et võtmehoiu jõustab kohustuste eraldamist.
- Kaaluge kliendi hallatavaid võtmeid, kus regulatsioon või lepinguline usaldus nõuab, et organisatsioon, mitte pakkuja, hoiab võtmeid.

### Turvake konteinereid, Kubernetest ja serverivaba

Iga arvutusmudel toob oma riskid.

- **Konteinerid:** ehitage minimaalsetest usaldatud baaspiltidest; skannige pilte haavatavuste suhtes enne juurutamist; käitage mitte-juurkasutajana; tehke failisüsteemid kirjutuskaitstuks, kus võimalik; ja ärge iial põimige saladusi piltidesse.
- **[Kubernetes](https://en.wikipedia.org/wiki/Kubernetes):** lubage RBAC ja piiritlege teenusekontod kitsalt; rakendage võrgupoliitikaid mikrosegmenteerimiseks; kasutage sisselaskekontrollereid ja poliitikamootoreid standardite jõustamiseks; piirake privilegeeritud konteinereid; isoleerige tundlikud töökoormused; ja hoidke juhtimistasand ning sõlmed paigatud.
- **Serverivaba:** rakendage vähimaid õigusi iga funktsiooni täitmisrollile (levinud ülemäärase õiguste andmise allikas); valideerige kõik sündmuse sisendid; hallake saladusi platvormi saladuste hoidla kaudu; ja jälgige anomaalseid kutsumismustreid.

Olenemata mudelist hoidke käituskeskkond paigatud ja pildid värsked. Konteiner on nii turvaline kui selle sees olev tarkvara.

### Hallake pilveturbe hoiakut pidevalt

Pilv muutub palju liiga kiiresti, et perioodilised käsitsi auditid sammu pidada suudaksid.

- Võtke kasutusele **pilveturbe hoiaku halduse (CSPM)** tööriistad, et pidevalt avastada valekonfiguratsioone, avalikku kokkupuudet ja poliitikarikkumisi üle kontode.
- Määratlege turbepoliitika koodina ja jõustage see juurutamise ajal, et halvad konfiguratsioonid blokeeritaks enne maandumist.
- Eelistage ennetust (piirded, mis peatavad valekonfiguratsiooni) avastamisele (hoiatused tagantjärele) ja kombineerige mõlemat.
- Hoidke täpset ressursside ja identiteetide inventuuri; te ei saa turvata seda, mida te ei näe.
- Jälgige ja parandage triivi deklareeritud taristu-koodina ja tegeliku töötava oleku vahel.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| RBAC | Lihtne, arusaadav, kerge auditeerida | Jäme, rollide plahvatus mastaabis |
| ABAC | Peen, kontekstiteadlik, skaleerub siltidega | Keeruline kavandada ja selle üle arutleda |
| Pakkuja hallatavad võtmed (KMS) | Lihtne, integreeritud, madal käitamiskoormus | Pakkuja hoiab võtmeid; vähem kontrolli |
| Kliendi hallatavad võtmed/HSM | Täielik kontroll, rahuldab rangeid mandaate | Käitamise üldkulu, võtmete kaotamise risk |
| Ennetavad piirded | Peatab valekonfiguratsiooni enne selle juhtumist | Võib blokeerida seaduspärast tööd, vajab häälestamist |
| Ainult avastav CSPM | Paindlik, mitteblokeeriv | Kahju võib tekkida enne avastamist |
| Mikrosegmenteerimine | Tugev külgliikumise tõkestamine | Käitamiskeerukus, poliitika laialivalgumine |

Domineeriv kompromiss on kontroll versus käitamiskoormus. Pingemad kontrollid (kliendi hallatavad võtmed, range mikrosegmenteerimine, ABAC) vähendavad riski, kuid nõuavad ekspertiisi ja hooldust, mida väikesed meeskonnad vaevaga ülal hoiavad. Õige tase sõltub sellest, kui tundlikud andmed on ja millised regulatsioonid kehtivad. Pragmaatiline lähenemine kihistab tugevad turvalised vaikeväärtused kõigile ja hoiab seejärel lisarangust kõrgeima riskiga süsteemidele ning eelistab automatiseeritud piireid, mis teevad turvalise valiku vaikeväärtuseks, mitte käsitsi distsipliiniks.

## Küsimused meeskonnaga arutamiseks

1. **Kuhu tõmbate kõvad konto- või projektipiirid ja mis kuulub igaühe sisse?** Pühendatud kontod ja projektid loovad tugevaima tõkestuse, mida pilv pakub, nii et arenduse kompromiteerimine ei jõua tootmiseni ja üks äriüksus ei saa teise andmeid puudutada. Otsustage oma piiriskeem enne, kui teie vara kasvab tuhandete kontodeni, sest isolatsiooni järelpaigaldamine lamedale struktuurile on aeglane ja riskantne. Ettevõtte ja riigi töö puhul vastavad need piirid puhtalt ka keskkondade eraldamisele, andmete klassifikatsioonile ja kahjustusulatuse piiridele, mida audiitorid ootavad näha. Tooge praegune diagramm sellest, millised töökoormused täna kontot jagavad, ja märkige, kus üks liiga lai roll hõlmab tootmist ja mittetootmist. Kui tundlikud andmed asuvad samas kontos katsetöökoormustega, on see piir, mida kõigepealt parandada.

2. **Mis on teie standard selle kohta, kes saab võtmeid hallata versus kes pääseb ligi krüpteeritud andmetele?** Krüpteerimine on nii tugev kui võtmehaldus ning võtmehoiu eraldamine andmejuurdepääsust muudab teie KMS-i kohustuste eraldamise jõustamispunktiks. Otsustage, kes võib võtmeid luua, pöörata ja kasutada, ning veenduge, et see hulk ei kattu inimestega, kes saavad lugeda andmeid, mida need võtmed kaitsevad. Reguleeritud ja riigi süsteemide puhul juhib see sageli valikut pakkuja hallatavate võtmete ja kliendi hallatavate võtmete või HSM-ide vahel, mis kannavad rohkem kontrolli ja rohkem võtmete kaotamise käitamisriski. Tooge oma praegused võtmepoliitikad ja kontrollige, kas mõni üksik identiteet saab nii võtit hallata kui ka selle taga olevaid andmeid lugeda, sest see on levinud vaikne lünk. Kui hoid ja juurdepääs ei ole lahutatud, kaitseb puhkeoleku krüpteerimine teid vähem, kui armatuurlaud viitab.

3. **Kuidas teete turvalised vaikeväärtused oma maandumistsoonis vältimatuks, mitte ainult soovitatuks?** Valekonfiguratsioon, mitte eksootilised ärakasutused, on pilverikkumiste peamine põhjus ja lahendus on ennetavad piirded, mis blokeerivad avaliku andmebaasi või krüpteerimata ämbri enne maandumist, mitte hoiatused tagantjärele. Otsustage, milliseid poliitikaid jõustate juurutamise ajal (avalikku salvestust pole, krüpteerimine vaikimisi sees, kohustuslikud sildid) ja milliseid ainult avastate ja raporteerite. Suure meeskonna jaoks tähendab nende kodeerimine maandumistsoonidesse ja taristu-koodina mallidesse, et iga uus konto pärib kaitse ilma meeskonnakohase vaevata, muutes turbe korduvast maksust ühekordseks investeeringuks. Tooge viimase kuu valekonfiguratsiooni leiud ja küsige, milliseid neist oleks ennetav piire täielikult peatanud. Kui teie hoiaku haldus on ainult avastav, võib kahju tekkida enne, kui keegi hoiatust näeb, seega viige kõrgeima mõjuga kontrollid ennetusse.

4. **Kuidas kaotate pikaealised staatilised mandaadid, katkestamata automatiseerimist, mis vaikselt neist sõltub?** Põimitud juurdepääsuvõtmed, mis iial ei aegu, on pilverikkumiste kõige levinumate põhjuste hulgas, sest üksainus lekkinud võti skriptis, logis või hoidlas annab ründajale püsiva juurdepääsu. Konkureeriv tõmme on käitamine: pärand-CI tööd, cron-ülesanded ja kolmanda osapoole lõimingud eeldavad sageli, et staatiline võti on olemas, ja selle ümberlülitamine lühiealistele tokenitele või töökoormuse identiteedi föderatsioonile võtab inseneeriaega, mida keegi ei ajastanud. Suure meeskonna jaoks hoiab jagatud migratsiooni tee (väljastage tokeneid automaatselt, seadke aegumisstandard ja andke hoiatus mis tahes uue pikaealise võtme peale) igat rühma leiutamast oma nõrgemat vastust. Tooge inventuur iga kasutuses oleva staatilise mandaadi, selle vanuse, kahjustusulatuse ja selle kohta, kas süsteem, mida see toidab, saab täna föderatiivset identiteeti vastu võtta. Ettevõtte ja riigi keskkondades siduge tähtaeg auditi- ja volitustsüklitega, sest mandaat, mis elab kauem kui seda loonud inimene, on täpselt leid, mis pidevat volitust peatab.

5. **Kui ressurss on valesti seadistatud või võti kompromiteeritud, kui kiiresti saate selle avastada, tõkestada ja parandada ning kas olete seda mõõtnud?** Avalik ämber või liiga lai roll on nii ohtlik kui aken, mille jooksul see avatuks jääb, seega on avastamise ja parandamise keskmine aeg number, mis teie kokkupuudet tegelikult piirab. Pinge on ennetavate piirete, mis peatavad vea juurutamise ajal, ja avastava hoiaku halduse, mis tabab läbi lipsanu, vahel ning teil on vaja ausaid numbreid mõlema kohta, mitte lohutavat eeldust, et piirded katavad kõike. Tooge oma viimase kvartali valekonfiguratsiooni ja triivi leiud ajatemplitega, mediaanaeg sisseviimisest parandamiseni ja võtmekompromiteerimise pööramise harjutuse kirje. Tuhandeid kontosid hõlmavate ettevõtte ja riigi varade jaoks leppige kokku, kes omab parandamist leiu puhul, mille omanikku ükski meeskond ilmselgelt ei ole, sest hoiatus ilma vastutava reageerijata on hoiatus, mis vananeb intsidendiks.

6. **Kuidas hoiate turbehoiaku järjepidevana üle mitme pilve, konto ja meeskonna, aeglustamata kõiki roomamiseni?** Mitmepilve- ja mitmekontoga varad killustuvad kiiresti: igal pakkujal on oma IAM-mudel, oma vaikeväärtused ja oma hoiakutööriistad, nii et ühes kohas jõustatud poliitika aegub vaikselt teises. Kompromiss on kesksel kontrollil, mis garanteerib järjepidevuse, ja kohalikul autonoomial, mis laseb meeskondadel kiiresti liikuda, ning kaldumine kumbki liiga kaugele kas blokeerib tarne või laseb standarditel triivida. Tooge oma praegune katvuskaart: millised kontod pärivad maandumistsooni piirded, millised on haldamata ja kus sama kontrolli väljendatakse kolmel erineval viisil üle pakkujate. Suure või avaliku organisatsiooni jaoks lisage auditinurk, sest audiitorid ootavad üht kaitstavat standardit, mida rakendatakse kõikjal, ning kontroll, mis eksisteerib teie esmases pilves, kuid mitte teisejärgulises, on lünk, mille otsustav ründaja või hindaja leiab esimesena.

## Sektori vaade

**Idufirma.** Kiirus ja ellujäämine võidavad, seega toetuge täielikult turvalistele vaikeväärtustele, mis tulevad tasuta: puhkeoleku krüpteerimine sees, salvestus privaatne, kui inimene seda ei ava, MFA juurkontol ja pakkuja sisseehitatud töökoormuse identiteet kleebitud juurdepääsuvõtmete asemel. Ärge püstitage CSPM platvormi ega käsitsi tehtud mikrosegmenteerimist, mida te ei suuda hooldada; üksainus piire, mis blokeerib internetti avatud andmebaasi, ostab suurema osa kaitsest ühe pärastlõuna töö eest. Hoidke kõike algusest taristu-koodina, et kõvendamine skaleeruks teiega, mitte muutuks hilisemaks ümberkirjutuseks.

**Väikeettevõte.** Pühendatud turbeinseneri ja kitsa eelarveta eelistage hallatud teenuseid, mille vaikeväärtused on juba kõvendatud ja mille võtmehaldus on teie eest tehtud, mitte ehitage oma KMS distsipliini. Käsitlege pilveturvet konfiguratsioonihügieeni küsimusena: teadke, millised ämbrid ja andmebaasid eksisteerivad, hoidke need privaatsena, nõudke MFA-d ja lülitage sisse pakkuja natiivsed hoiakukontrollid, mis tulevad lisakuluta. Kui ostate tööriistu, eelistage neid, mis märgivad avaliku kokkupuute ja krüpteerimata salvestuse karbist välja, sest need kaks viga põhjustavad enamiku välditavaid rikkumisi.

**Suurettevõte.** Tegelik probleem on järjepidevus tuhandete kontode ja paljude meeskondade üle, seega on töö platvormitöö: maandumistsoonid, mis valmistavad iga konto ette kõvendatuna, piirded jõustatud poliitika-koodina ja CSPM, mis skannib pidevalt triivi. Standardiseerige IAM-mudel, võtmehoiu reeglid ja segmenteerimise lähtetase, et rühmad lõpetaksid nõrgemate versioonide uuesti leiutamise, ning mõõtke hoiakut üle vara, mitte uskuge iga meeskonna sõna. Eelarvestage pidev inseneeria poliitikate ajakohasena hoidmiseks, kui pakkujad lisavad teenuseid ja vara kasvab.

**Riigisektor.** Hankereeglid, andmete asukoha mandaadid ja volitusrežiimid kujundavad iga valiku, seega teenivad turbekontrollid ka auditi tõenditena. Eelistage FIPS-valideeritud võtmehaldust andmejuurdepääsust lahutatud hoiuga, isoleeritud piirkondi, mis hoiavad andmeid riigipiiride sees, ning allkirjastatud skannitud konteineripilte range sisselaskekontrolliga. Avaldage kaitsemeetmed, mida saate, toitke pidev hoiaku haldus otse jätkuvasse volitusse ning nõudke tarnijatelt oma vaikekonfiguratsioonide avalikustamist ja segmenteerimise ning võtmehoiu kontrollide toetamist, mida teie klassifikatsioonipiirid nõuavad.

## Näited

**Idufirma.** Väike idufirma käitab kõike ühes pilvekontos ega saa mehitada platvormimeeskonda, seega toetub see vaikeväärtustele, mis tarnitakse turvalisena: puhkeoleku krüpteerimine vaikimisi sees, salvestusämbrid privaatsed, kui inimene neid selgesõnaliselt ei ava, ja MFA nõutav juurkontol. CI-sse kleebitud pikaealiste juurdepääsuvõtmete asemel kasutab see pakkuja sisseehitatud töökoormuse identiteeti, nii et torustik saab lühiealised mandaadid automaatselt. Üksainus tasuta piire, mis märgib iga internetti avatud andmebaasi, päästab neid kõige levinumast ja kõige kallimast pilvevigast, seadistamiskuluga üks pärastlõuna.

**Suurettevõte.** Meediaettevõte, mis käitab tuhandeid kontosid kahe pilvepakkuja üle, jõustab maandumistsooni mustri: iga konto valmistatakse ette mallist puhkeoleku krüpteerimisega vaikimisi, salvestusel avalikku juurdepääsu pole, kohustuslikud sildid ja piirdepoliitikate lähtetase. CSPM skannib pidevalt triivi ning töökoormuse identiteedi föderatsioon on kaotanud pikaealised võtmed CI süsteemidest. Kui arendaja üritab kogemata andmebaasi internetti avada, blokeerib ennetav poliitika muudatuse ja avab pileti automaatselt.

**Riigisektor.** Kaitseasutuse lähedane amet töötab isoleeritud pilvepiirkonnas, kus andmete asukohta jõustab poliitika, nii et andmed ei lahku riigipiiridest. Kõige tundlikumad võtmed elavad FIPS-valideeritud (Federal Information Processing Standards) HSM-ides, võtmehoiu on andmejuurdepääsust lahutatud kohustuste eraldamise jõustamiseks. Kubernetese klastrid kasutavad rangeid võrgupoliitikaid ja sisselaskekontrolle; iga konteineripilt skannitakse ja allkirjastatakse enne käitamise lubamist. Pidev hoiaku haldus toidab otse ameti jätkuva volituse tõendeid.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Taristu- ja pilveturve on koht, kus väike investeering hoiab ära katastroofilised pealkirjatasemel kaotused. Omamise kogukulu hõlmab CSPM tööriistu, võtmehaldusteenuseid, inseneeriaega vähimate õiguste IAM-i ja segmenteerimise kavandamiseks ning pidevat vaeva poliitikate ajakohasena hoidmiseks. Need kulud on päris, kuid tagasihoidlikud. Nende vahelejätmise kulu on üksainus valesti seadistatud ressurss, mis paljastab terve kliendiandmebaasi, koos järgnevate regulatiivsete trahvide, teavituskulude ja püsiva kaubamärgikahjuga. Pilve valekonfiguratsiooni rikkumised on tööstuse kõige levinumate ja kõige ennetatavamate intsidentide hulgas.

Automatiseerimine ja taaskasutus võimendavad ROI-d. Kodeerige turvalised vaikeväärtused maandumistsoonidesse ja taristu-koodina mallidesse ning iga uus konto ja töökoormus pärib kaitse ilma meeskonnakohase vaevata, muutes turbe korduvast käsitsimaksust ühekordseks platvormiinvesteeringuks. Riigi ja reguleeritud ettevõtete jaoks vähendab tugev hoiaku haldus ka auditite ja pideva volituse kulu, tootes tõendeid automaatselt. Juhtumi esitamisel juhtkonnale rõhutage, et identiteedi- ja konfiguratsioonikiht on nüüd peamine rikkumisvektor, et valekonfiguratsioon on ennetatav ja et piirded vähendavad nii riski kui ka käsitsi ülevaatuse hõõrdumist.

## Antimustrid ja lõksud

- **Metamärgiõigused.** Laia `*` juurdepääsu andmine „et asjad tööle saada“ ja selle mitte kunagi pingutamine.
- **Pikaealised staatilised võtmed.** Skriptidesse ja CI-sse põimitud juurdepääsuvõtmed, mis iial ei aegu ja lõpuks lekivad.
- **Lamedad võrgud.** Segmenteerimist pole, nii et üks kompromiteeritud host jõuab kõigeni.
- **Avalik kogemata.** Internetti avatud salvestus ja andmebaasid vaike- või hooletute seadete kaudu.
- **Krüpteerimine ilma võtmedistsipliinita.** Krüpteerimise lubamine, kuid võtmejuurdepääsu laiali jätmine või mitte kunagi pööramine.
- **Konteineripiltidesse põimitud saladused.** Mandaadid konteineripiltides, mis levivad kõikjale, kus pilti käitatakse.
- **Üleõiguste serverivabad rollid.** Funktsioonidele antud palju rohkem, kui nad vajavad, sest piiritlemine jäeti vahele.
- **Ainult auditi hoiak.** Valekonfiguratsioonide avastamine tagantjärele, selle asemel et neid juurutamise ajal ennetada.
- **Triivi eiramine.** Töötava keskkonna lahknema laskmine taristu-koodist, kuni keegi ei tea päris olekut.

## Küpsusmudel

**Tase 1: algatamine.** Käsitsi ettevalmistamine, mida juhib see, kes ressurssi vajab. Laiad metamärgiõigused ja pikaealised staatilised võtmed. Lamedad võrgud ilma segmenteerimiseta. Krüpteerimine rakendatud ebajärjekindlalt, kui üldse. Hoiaku haldust pole; valekonfiguratsioonid ilmnevad alles pärast seda, kui intsident küsimuse sunnib.

**Tase 2: arendamine.** Ilmuvad mõned IAM-rollid ja MFA ning puhkeoleku krüpteerimine on suurte hoidlate jaoks sisse lülitatud, kuid praktika erineb meeskonniti. Olemas on põhilised võrgukihid ilma vaikimisi keelamiseta. Konfiguratsiooniülevaatused toimuvad perioodiliselt ja käsitsi. Taristu on osaliselt koodina määratletud, nii et kõvendamine sõltub sellest, milline rühm kontot ette valmistas.

**Tase 3: standardimine.** Vähimate õigustega RBAC ja ABAC lühiealiste mandaatidega on dokumenteeritud ja jõustatud kogu organisatsioonis. Segmenteerimine kasutab vaikimisi keelatud ida-lääne liiklust. Krüpteerimine ülekandel ja puhkeolekus on vaikimisi sees, võtmed KMS-is pööramisajakava alusel ja hoid andmejuurdepääsust lahutatud. Konteineri- ja Kubernetese kõvendamine on standard ning CSPM töötab määratletud poliitikate vastu, mida rakendatakse järjepidevalt üle iga konto.

**Tase 4: juhtimine.** Hoiakut mõõdetakse, mitte ei eeldata. Jälgite nimetatud mõõdikuid lähtetasemete ja sihtide suhtes: vähimate õiguste lähtetasemes olevate identiteetide osa, valekonfiguratsioonide ja triivi avastamise ning parandamise keskmine aeg, piirete ja CSPM katvus üle kontode, võtmete pööramise vastavus ja allesjäänud pikaealiste mandaatide arv. Leide sorteeritakse kahjustusulatuse järgi, parandamisel on omanik ja teenustaseme eesmärk ning nende numbrite trend juhib, kuhu järgmine kõvendamisvaev läheb.

**Tase 5: orkestreerimine.** Turvalised vaikeväärtused on ehitatud maandumistsoonidesse ja taristu-koodi, nii et iga ressurss sünnib kõvendatuna, ning kontrollid kohanduvad, kui vara ja ohupilt nihkuvad. Mikrosegmenteerimine kasutab identiteeditundlikku poliitikat; kliendi hallatavad võtmed ja HSM-id kaitsevad kõrgeima kindlustundega süsteeme hoiu eraldamisega. Ennetavad piirded blokeerivad valekonfiguratsiooni juurutamise ajal, triiv avastatakse ja parandatakse automaatselt ning hoiakutõendid toidavad pidevat volitust automaatselt. Turve on lõimitud tarne- ja riskiplaneerimisega ning organisatsioon saadab rutiinselt pensionile ja piiritleb kontrolle uuesti, kui pakkujad, teenused ja regulatsioonid muutuvad.

## Arutelumõtted

1. Kus on ABAC oma keerukuse väärt versus RBAC-i juurde jäämine teie keskkonnas?
2. Kuidas kaotada pikaealised mandaadid, katkestamata pärandautomatiseerimist?
3. Milline on õige jaotus ennetavate piirete ja avastava hoiaku halduse vahel?
4. Millised süsteemid õigustavad kliendi hallatavaid võtmeid või HSM-e, arvestades nende käitamiskulu?
5. Kuidas hoida vähimaid õigusi vaikselt tagasi ülemäärasteks õigusteks kuhjumast?
6. Kuidas peaks mitmepilvekeerukus muutma teie lähenemist järjepidevale hoiakule ja poliitikale?

## Põhijäreldused

- Identiteet on uus perimeeter; investeerige vähimate õigustega IAM-i lühiealiste mandaatidega.
- Segmenteerige võrke ja mikrosegmenteerige töökoormusi kompromiteerimise tõkestamiseks.
- Krüpteerige ülekandel ja puhkeolekus vaikimisi ning hallake võtmeid KMS/HSM-iga ja hoiu eraldamisega.
- Kõvendage konteinereid, Kubernetest ja serverivaba; hoidke käituskeskkonnad ja pildid paigatud.
- Eelistage ennetavaid piirdeid tagantjärele avastamisele ning hallake hoiakut pidevalt.
- Ehitage turvalised vaikeväärtused maandumistsoonidesse ja taristu-koodi, et kaitse skaleeruks automaatselt.
- Valekonfiguratsioon, mitte eksootilised ärakasutused, on pilverikkumiste peamine põhjus ja see on ennetatav.

## Viited ja lisalugemine

- National Institute of Standards and Technology, *SP 800-207: Zero Trust Architecture*
- Centre for Internet Security, *CIS Benchmarks* (pilvepakkujad, Kubernetes, Docker)
- Cloud Security Alliance, *Cloud Controls Matrix* ja *Security Guidance for Cloud Computing*
- NIST, *SP 800-190: Application Container Security Guide*
- Liz Rice, *Container Security*
- Marco Lancini jt, *Cloud security posture and detection* inseneeria kirjandus
- Pakkuja Well-Architected turbesambad (tarnijaneutraalse arhitektuurilise juhisena)
