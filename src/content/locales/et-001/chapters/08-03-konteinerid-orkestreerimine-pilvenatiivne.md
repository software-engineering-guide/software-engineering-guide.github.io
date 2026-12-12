# 8.3 Konteinerid, orkestreerimine ja pilvenatiivne

## Ülevaade ja motivatsioon

[Konteiner](https://en.wikipedia.org/wiki/OS-level_virtualization) pakendab rakenduse koos selle sõltuvustega üheks teisaldatavaks, isoleeritud üksuseks. See töötab ühtemoodi sülearvutis, testkeskkonnas ja tootmises. Orkestreerimisplatvormid, kõige tuntum [Kubernetes](https://en.wikipedia.org/wiki/Kubernetes), ajastavad ja haldavad suurt hulka konteinereid masinaparkide üle. Need käsitlevad paigutamist, skaleerimist, tervist, võrgundust ja taastamist. [Pilvenatiivne](https://en.wikipedia.org/wiki/Cloud-native_computing) on laiem arhitektuuristiil, mis on ehitatud nendele alustele: rakendused, mis on kavandatud lõdvalt seotud, sõltumatult juurutatavate, horisontaalselt skaleeruvate teenustena, mis eeldavad dünaamilist, isetervendavat taristut.

Suurte meeskondade jaoks lahendavad konteinerid ja orkestreerimine ühe raske probleemi. Peate käitama paljusid teenuseid, mida on ehitanud paljud meeskonnad, töökindlalt ja tõhusalt jagatud taristul. Konteinerid annavad igale meeskonnale järjepideva pakendamise ja käitusaja lepingu, mis pensionistab „töötab minu masinas“ klassi rikked. Orkestreerimine peidab üksikud masinad ühise aluspinna taha, nii et meeskonnad juurutavad platvormile, mitte serveritele. See standardimine on see, mis laseb teil käitada sadu või tuhandeid teenuseid, ilma et iga meeskond leiutaks juurutamist, skaleerimist ja vastupidavust uuesti.

Ettevõtte ja valitsuse kasutuselevõtjad saavad teisaldatavuse, vastupidavuse ja tee lukustusest eemale. Vastutasuks päritavad nad päris keerukuse ja uued turbevastutused. Konteineriplatvorm on võimas just seetõttu, et see on programmeeritav ja dünaamiline, mis tähendab, et peate seda hoolikalt valitsema. Pildi päritolu, mitme rentniku isolatsioon, võrgupoliitika ja kulu muutuvad kõik platvormitaseme muredeks. Avaliku sektori kasutuselevõtjad lisavad üha enam suveräänsusnõudeid: kontroll selle üle, kus andmed asuvad ja kes neile juurde pääseb. See teeb võime käitada järjepidevaid töökoormusi üle valitud keskkondade strateegiliseks võimekuseks, mitte ainult tehniliseks detailiks.

## Põhiprintsiibid

- Pakendage rakendused väikeste, ühe otstarbega, muutumatute konteineripiltidena.
- Praktiseerige pildihügieeni: minimaalsed baaspildid, kinnitatud versioonid, haavatavuste suhtes skaneeritud ja allkirjastatud.
- Kavandage rakendused olekuta ja horisontaalselt skaleeruvaks, kus võimalik, väliseks viies oleku.
- Käsitlege orkestreerimisplatvormi soovitud oleku mudelit tõeallikana ja laske sel ennast tervendada.
- Jõustage isolatsioon ja vähimad õigused rentnike, töökoormuste ja nimeruumide vahel.
- Järgige [kaheteistkümne teguri](https://en.wikipedia.org/wiki/Twelve-Factor_App_methodology) põhimõtteid, metoodikat ühekordselt kasutatavate, konfiguratsiooni välja viivate, horisontaalselt skaleeruvate rakenduste ehitamiseks, ja laiendage neid hajussüsteemide tegelikkusele.
- Tehke kulu esmajärgu, nähtavaks inseneerimurekohaks, mitte järelmõtteks.
- Eelistage teisaldatavaid, standarditel põhinevaid abstraktsioone strateegilise paindlikkuse säilitamiseks.

## Soovitused

### Praktiseerige ranget pildihügieeni

Konteineripilt on teie usalduse ja juurutamise põhiüksus, seega käsitlege seda nii. Alustage minimaalsetest, usaldatud baaspiltidest rünnakupinna kahandamiseks. Kinnitage sõltuvuse ja baaspildi versioonid reprodutseeritavuse jaoks. Skaneerige iga pilt teadaolevate haavatavuste suhtes ehitustorustikus ja blokeerige need, millel on kriitilised leiud. Allkirjastage pildid ja kontrollige allkirju juurutamise ajal, nii et töötavad ainult kinnitatud, muutmata pildid. Hoidke kureeritud sisemist registrit karastatud baaspiltidest, millest meeskonnad ehitavad. See levitab häid turbevaikeväärtusi automaatselt.

### Kasutage Kubernetese mustreid, mitte leiutage neid uuesti

Kubernetes premeerib meeskondi, kes võtavad omaks selle väljakujunenud mustrid, ja karistab neid, kes selle mudeliga võitlevad. Kasutage deklaratiivseid manifeste soovitud oleku jaoks. Lisage tervisesondid, et platvorm saaks ebatervislikke instantse tuvastada ja asendada. Seadke ressursinõuded ja piirangud, et ajastaja saaks töökoormusi ohutult pakkida. Kasutage horisontaalset automaatskaleerimist elastse nõudluse jaoks. Operatiivloogika jaoks, mis peab jooksma pidevalt, näiteks andmebaasi haldamine, sertifikaatide rotatsioon või kohandatud ressursside ühitamine, kasutage operaatorimustrit, mis kodeerib inimeste operatiivteadmised tarkvarasse, mis jälgib olekut ja tegutseb. Vastupanege tungile ehitada platvormi peale eritellimusorkestreerimist. Eelistage natiivseid konstruktsioone.

### Kavandage mitme rentniku tugi tahtlikult

Kui paljud meeskonnad jagavad klastrit, on isolatsioon turbe- ja töökindlusnõue, mitte meeldivus. Kasutage nimeruume rentniku piiridena. Jõustage ressursikvoote, et ükski rentnik ei saaks teisi näljutada. Rakendage võrgupoliitikaid, et piirata liiklust selgesõnaliselt lubatuga. Kasutage [rollipõhist juurdepääsukontrolli](https://en.wikipedia.org/wiki/Role-based_access_control) (RBAC), et piirata, mida iga meeskond teha saab. Tugevamate isolatsioonivajadustega töökoormuste jaoks kaaluge eraldi klastreid või tugevamat liivakasti. Otsustage vara, kas teie mudel on pehme mitme rentniku tugi (usaldatud sisemeeskonnad) või kõva mitme rentniku tugi (vastastikku umbusaldavad töökoormused), sest need kaks nõuavad väga erinevaid kontrolle.

### Ehitage pilvenatiivselt, kaksteist tegurit ja kaugemale

Kaheteistkümne teguri metoodika oma selgesõnaliste sõltuvuste, keskkonnas oleva konfiguratsiooni, olekuta protsesside, ühekordsuse ja nii edasi on endiselt suurepärane baas teenustele, mis õitsevad dünaamilisel platvormil. Laiendage seda hajussüsteemide lisatud tegelikkuse jaoks. Kavandage osalise rikke jaoks. Tehke operatsioonid idempotentseks ja korduskatsetatavaks. Eksponeerige tervist ja telemeetriat. Käsitlege jälgitavust sisseehitatud funktsioonina, mitte lisandina. Viige kogu olek hallatud andmeteenustesse, nii et rakenduse instantsid jäävad ühekordseks ja horisontaalselt skaleeruvaks.

### Planeerige mitme pilve, hübriid- ja suveräänsed strateegiad pragmaatiliselt

Teisaldatavus on väärtuslik, kuid taotlege seda avatud silmadega. Standardiseerige teisaldatavatele abstraktsioonidele, nagu konteinerid, Kubernetes ja avatud API-d, nii et töökoormused saaksid vajadusel liikuda. Kuid vältige lõksu, et keelduda igast hallatud teenusest, mis vahetab päris tootlikkuse hüpoteetilise teisaldatavuse vastu. Hübriid- ja suveräänsete nõuete jaoks kavandage nii, et samu töökoormusi ja torustikke saaks käitada valitud piirkonnas, privaatses andmekeskuses või suveräänses pilves, mis vastab jurisdiktsiooni- ja andmeasukoha reeglitele. Tehke suveräänsuse ja asukoha piirid arhitektuuris ja poliitikas selgesõnaliseks.

### Tehke kulu nähtavaks FinOpsiga

Elastsetes pilvekeskkondades on kulu otsene tagajärg inseneriotsustest, seega andke inseneridele nähtavus ja vastutus. Märgistage ressursid kulujaotuseks. Omistage kulutus meeskondadele ja teenustele. Näidake kulu andmeid koos jõudlusmõõdikutega. Mõõtke töökoormused õigeks, kasutage automaatskaleerimist nõudlusele vastamiseks ja nõudke tagasi tühjalt seisvad ressursid. Kehtestage FinOpsi praktika, mis toob kokku inseneeria, rahanduse ja toote, nii et pilvekulutus muutub jagatud, pidevaks vastutuseks, mitte kvartaalseks üllatuseks.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused | Parim sobivus |
|---|---|---|---|
| Kubernetes | Võimas, teisaldatav, tohutu ökosüsteem | Järsk keerukus; operatiivkoormus | Palju teenuseid mastaabis |
| Hallatud konteineriteenus | Vähem operatsioonikoormust; kiirem algus | Mõningane lukustus; vähem kontrolli | Meeskonnad, kes tahavad lihtsust |
| Üks jagatud klaster | Tõhus ressursikasutus | Raskem isolatsioon; plahvatusraadius | Usaldatud sisemised rentnikud |
| Klaster rentniku kohta | Tugev isolatsioon | Kõrgem kulu ja üldkulu | Umbusaldavad või reguleeritud töökoormused |
| Mitme pilve teisaldatavus | Paindlikkus; väldib lukustust | Madalaima ühisnimetaja teenused | Strateegilise riski leevendamine |
| Sügavad ühe pilve hallatud teenused | Maksimaalne tootlikkus | Tarnijast sõltuvus | Kiirusele keskendunud meeskonnad |

Üldine kompromiss on võimekus versus keerukus. Kubernetes ja pilvenatiivsed arhitektuurid annavad elastsuse, vastupidavuse ja kiiruse. Kuid need panevad olulise operatiivse ja kognitiivse koormuse, mida väikesed meeskonnad rutiinselt alahindavad. Samamoodi vahetab täieliku [mitme pilve](https://en.wikipedia.org/wiki/Multicloud) teisaldatavuse taga ajamine tootlikkust valikuvõimaluse vastu. Õige vastus sõltub mastaabist ja riskist. Suured organisatsioonid paljude meeskondade ja tugevate valitsemisvajadustega õigustavad investeeringut tavaliselt. Väiksemaid pingutusi teenindavad sageli paremini hallatud teenused, mis keerukuse peidavad.

## Küsimused meeskonnaga arutamiseks

1. **Kas allkirjastate pildid ja kontrollite allkirju juurutamise ajal ning kas kriitiline haavatavus tegelikult ehituse blokeerib?** Pilt on teie usalduse üksus, seega väärib selle ümber olev tarneahel kõvasid väravaid, mitte hoiatusi. Otsustage, kas töötada saavad ainult allkirjastatud, kontrollitud pildid, kas skaneerimine blokeerib kriitilisi leide või lihtsalt logib need ja kes hooldab kureeritud karastatud baaspiltide registrit, millest meeskonnad ehitavad. Ettevõtte ja valitsuse töökoormuste jaoks on see sageli vastavusnõue ning see on ka teie parim kaitse mürgitatud sõltuvuse eest, mis tootmisse jõuab. Tooge praegune seis: mitu protsenti töötavatest piltidest tuleb teie karastatud baasist, mitmel on paikamata kriitilisi CVE-sid ja kas mõnda allkirjastamata pilti saab praegu ajastada. Kui kriitiline leid juurutamist ei peata, on teie skanner dekoratsioon.

2. **Kuidas ressursinõuded, piirangud ja kvoodid takistavad ühel töökoormusel naabreid näljutamast, jättes kalli mahutavuse tühjalt seisma?** Jagatud klastris võib töökoormus ilma piiranguteta kokku jooksutada või kägistada kõike enda ümber ning liiga heldelt seatud kvoodid raiskavad kasutusmäära võite, mis platvormi õigustavad. Otsustage mõistlikud vaikeväärtused, kes neid häälestab ja kuidas tabate töökoormusi, millel pole nõudeid üldse seatud. Mastaabis on see nii töökindluse kui ka kulukontroll, sest õigeks mõõtmine on koht, kus suur osa FinOpsi kokkuhoiust elab. Tooge andmeid: praegune klastri kasutusmäär, kui sageli töökoormusi välja tõrjutakse või kägistatakse ja millistel nimeruumidel kvoote pole. Eesmärk on tihe, ohutu pakkimine, seega käsitlege puuduvaid piiranguid defektina, mille platvorm tagasi lükkab.

3. **Millist olekut tohib konteineris elada ja kuhu kõik muu läheb?** Pilvenatiivne vastupidavus sõltub ühekordsetest instantsidest, mida platvorm saab oma äranägemisel ümber ajastada, ja see peab paika ainult siis, kui oluline olek elab hallatud andmeteenustes, mitte konteineri kohalikul kettal. Otsustage reegel selgesõnaliselt, sest olek, mis on kogemata konteinerisse salvestatud, muutub andmekaotuseks järgmisel ümberajastamisel. Vanemaid rakendusi migreerivate meeskondade jaoks on see sageli raskeim osa, sest pärandteenused eeldavad stabiilset kohalikku failisüsteemi. Tooge inventuur: millised teenused kirjutavad kohalikku olekut, millised toetuvad kleepuvatele seanssidele või sõlme afiinsusele ja mis oleks vaja igaüks välja viia. Kuni olek ei ole väline, on teil konteinerid, mis näevad elastsed välja, kuid mida tegelikult liigutada ei saa.

4. **Kui paljud meeskonnad jagavad klastrit, kas teie isolatsioonimudel on tahtlikult valitud pehme või kõva mitme rentniku toena ja kas kontrollid vastavad sellele valikule?** Nimeruumid eraldavad usaldatud sisemeeskondi, kuid need ei hoia töökoormust, mis on aktiivselt vaenulik või kompromiteeritud, ning pehme rentnikutoe käsitlemine nagu see oleks kõva on turbeintsident, mis ootab juhtumist. Otsustage töökoormuse kaupa, kas rentnikud vajavad lihtsalt õiglast jagamist või tuleb eeldada, et nad umbusaldavad üksteist, seejärel sobitage kontrollid: nimeruumid, kvoodid, võrgupoliitikad ja RBAC pehme juhtumi jaoks, eraldi klastrid või tugevam liivakast kõva juhtumi jaoks. Suure organisatsiooni jaoks juhib see otsus otse kulu, sest klaster rentniku kohta on palju kallim kui jagatud nimeruumid, nii et soovite isolatsioonieelarvet kulutada ainult seal, kus ohumudel seda nõuab. Tooge rentnike inventuur: millised töökoormused jagavad täna klastrit, millised käsitlevad reguleeritud või väljapoole suunatud liiklust ja kus võrgupoliitika on ikka vaikimisi lubav. Ettevõtte ja valitsuse keskkondades on umbusaldavate töökoormuste segamine pehme rentnikutoe all just see leid, mille audiitor märgib, seega nimetage piir enne neid.

5. **Kui palju maksate mitme pilve teisaldatavuse eest ja kas te seda iial tegelikult kasutate?** Konteinerite, Kubernetese ja avatud API-dele standardiseerimine hoiab töökoormused liigutatavatena, kuid igast hallatud teenusest keeldumine selle võimaluse säilitamiseks vahetab päris igapäevase tootlikkuse teisaldatavuse vastu, mida organisatsioon ei pruugi iial teostada. Otsustage, kus teisaldatavus on tõeline nõue, näiteks suveräänsuse või väljumiskohustus, mille olete allkirjastanud, versus kus see on lohutushuvi, mis aeglustab iga meeskonda. Konkureeriv kaalutlus on kiirus: sügavad hallatud teenused tarnivad funktsioone kiiremini ja madalaima ühisnimetaja arhitektuur on alaline maks igale meeskonnale. Tooge tõendid: milliseid hallatud teenuseid olete vältinud ja mis see inseneeriaajas maksis, kas olete kunagi töökoormust pakkujate vahel liigutanud ja mida teie lepingud tegelikult nõuavad. Valitsuse ja reguleeritud kasutuselevõtjate jaoks võivad andmeasukoha ja suveräänse pilve reeglid teha teisaldatavuse läbiräägitamatuks, seega kavandage nii, et samad manifestid ja torustikud töötavad suveräänses piirkonnas ja privaatses enklaavis, kuid olge aus, et see on vastavuskulu, mitte tasuta kindlustus.

6. **Kas iga meeskond näeb, mida ta kulutab, ja kas keegi omab arvet enne, kui see muutub üllatuseks?** Elastsel platvormil on kulu otsene väljund inseneriotsustest, ometi kogunevad ilma kulujaotuse siltide ja nähtavate armatuurlaudadeta kulutused jagatud kogumisse, mille eest keegi end vastutavana ei tunne, kuni rahandus eskaleerub. Otsustage, kuidas omistate kulu meeskondadele ja teenustele, kes seda vaatab ja kas insenerid näevad kulu jõudlusmõõdikute kõrval või kuulevad sellest ainult kord kvartalis. Pinge on vastutuse ja hõõrdumise vahel: suruge kulu liiga kõvasti ja iga otsus muutub eelarvelepinguks, ignoreerige seda ja tühjalt seisvad, ülemõõdetud töökoormused vaikselt liituvad. Tooge numbrid: praegune kulutus meeskonna kaupa, kui palju mahutavust seisab tühjalt või on ülemõõdetud ja kui kiiresti põgenev töökoormus märgataks. Ettevõtte ja valitsuse eelarvete jaoks on omistamata pilvekulu nii valitsemisviga kui ka päris finantsrisk, seega püstitage FinOpsi praktika, mis paneb inseneeria, rahanduse ja toote samasse vestlusse, mitte ühitage pärast fakti.

## Sektori vaade

**Idufirma.** Haarake hallatud konteineriteenuse järele, mitte iseenda hostitud Kubernetese klastri järele: paari teenuse ja platvormiinseneri puudumisel on juhtimistasandid segaja, mida te endale lubada ei saa. Pakendage väikesed pildid minimaalsest baasist, kinnitage versioonid, lisage ehitusele üks haavatavusskaneerimine ja viige kogu olek hallatud andmebaasi, et instantsid jääksid ühekordseks. Jätke nimeruumid, operaatorid ja mitme pilve teisaldatavus vahele, kuni teil on tegelikult teenused ja inimesed, mis neid õigustavad.

**Väikeettevõte.** Ilma pühendatud platvormispetsialisti ja kitsa eelarveta toetuge tugevalt hallatud teenustele ja laske pakkujal käitada orkestreerimist, mida peaksite muidu mehitama. Käsitlege konteineri põhitõdesid oma turbepõrandana: minimaalsed pildid, versioonide kinnitamine ja skaneerimine torustikus annavad suurema osa kaitsest väikese vaevaga. Eelistage toetatud platvormi ostmist selle ehitamisele ja hoidke piisavalt teisaldatavust, standardsed konteinerid ja avatud API-d, et te ei jääks lõksu, kui hinnad või tingimused muutuvad.

**Suurettevõte.** Ülesanne on platvormi valitsemine üle paljude meeskondade: keskne platvormimeeskond, mis pakub karastatud baaspilte, allkirjastamis- ja skaneerimisväravaid, nimeruumipõhist rentnikutuge kvootide, võrgupoliitika ja RBAC-iga, pluss kulujaotuse silte ja FinOpsi armatuurlauda. Standardiseerige juurutuse leping, et sajad teenused töötavad samamoodi, ning hallake turvet, mitme rentniku tuge ja kulu tsentraalselt, samal ajal kui meeskonnad juurutamist ise teenindavad. Rahastage platvormimeeskonda korralikult, sest alaressursseeritud platvormist saab kitsaskoht, mida kogu organisatsioon ootab.

**Riigisektor.** Suveräänsus, andmeasukoht ja avalik vastutus kujundavad arhitektuuri. Käitage töökoormusi standardsetel konteineritel ja Kubernetesel, nii et samad torustikud töötavad suveräänses piirkonnas ja akrediteeritud kohapealses enklaavis, ning kodeerige asukoha ja juurdepääsu piirid poliitikana, mitte konventsioonina. Tõmmake pilte sisemisest karastatud registrist, rakendage kõva mitme rentniku tuge kõige tundlikumatele andmetele ja hoidke teisaldatavust, mis annab teile vastupidavuse ja läbirääkimishoova, sest hankereeglid keelavad sageli ühe tarnija lukustuse.

## Näited

**Idufirma.** Kuue inimesega idufirma pakendab oma kaks teenust väikesteks konteineripiltideks, mis on ehitatud minimaalsest baasist, ja käitab neid hallatud konteineriteenusel, mitte iseenda hostitud Kubernetese klastril, nii et keegi ei pea juhtimistasandeid hoidma. Nad kinnitavad baaspildi versioonid ja lisavad oma ehitusele haavatavusskaneerimise, kuid jätavad tahtlikult raskemad orkestreerimisfunktsioonid vahele, kuni neil on tegelikult rohkem kui käputäis teenuseid. Olek elab hallatud Postgresi andmebaasis, mis hoiab konteinerid ühekordsetena ja laseb platvormil neid taaskäivitada või skaleerida ilma andmekaotuseta.

**Suurettevõte.** Telekommunikatsiooniettevõte käitab mitusada [mikroteenust](https://en.wikipedia.org/wiki/Microservices) jagatud Kubernetese klastritel. Platvormimeeskond pakub karastatud baaspilte, jõustab pildi allkirjastamist ja haavatavuse väravaid ning isoleerib äriüksused nimeruumidesse kvootide, võrgupoliitikate ja RBAC-iga. Kulujaotuse sildid ja FinOpsi armatuurlaud omistavad kulutuse igale tootesarjale ning automaatskaleerimine mõõdab mahutavuse nõudluse järgi õigeks. Tooteeskonnad juurutavad kümneid kordi päevas järjepidevale platvormile ilma servereid haldamata. Ettevõte hoiab turbe ja kulu üle keskset kontrolli.

**Riigisektor.** Riiklik terviseteenistus peab hoidma kodanike andmeid riigipiiride sees ja riikliku õigusliku kontrolli all. See käitab oma töökoormusi suveräänses pilvepiirkonnas standardsete konteinerite ja Kubernetesega, nii et samad torustikud töötavad ka kohapealses akrediteeritud keskkonnas kõige tundlikumate andmete jaoks. Andmeasukoha ja juurdepääsu piirid on kodeeritud poliitikana, pildid tõmmatakse sisemisest karastatud registrist ja kõva mitme rentniku tugi isoleerib tundlikud töökoormused. Teisaldatavus suveräänse piirkonna ja privaatse enklaavi vahel annab teenusele vastupidavuse ja läbirääkimishoova ilma vastavusest loobumata.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Konteinerite ja orkestreerimise ROI tuleb kõrgemast ressursikasutusest, kiiremast ja töökindlamast juurutamisest, elastsest skaleerimisest, mis sobitab kulutuse nõudlusega, ja paranenud vastupidavusest isetervendamise kaudu. Ühisele platvormile standardimine vähendab dubleeritud vaeva meeskondade vahel ja kiirendab sisseelamist, sest iga teenus järgib sama juurutus- ja operatiivlepingut.

TCO analüüs peab olema aus operatiivkoormuse suhtes. Kasutuselevõtu kulud hõlmavad platvormiinseneeria personali, koolitust, turbetööriistu piltidele ja klastritele ning platvormi enda käitamise jätkuvat vaeva. Mitte-omaksvõtmise kulu hõlmab ebajärjekindlat eritellimusjuurutust meeskondade üle, kallite taristu halba kasutamist, habrast käsitsi skaleerimist ja raskust vastupidavus- ning suveräänsusnõudeid täita. Juhtkonnale toetub juhtum mastaabile. Teatud arvu teenuste all ei pruugi keerukus end ära tasuda ja hallatud teenus on targem. Kuid ettevõtte ja valitsuse mastaabis on valitsetud pilvenatiivne platvorm tavaliselt kõige kulutõhusam ja vastupidavam alus, tingimusel et rahastate platvormimeeskonda seda korralikult käitama.

## Antimustrid ja lõksud

- **Paksud, skaneerimata pildid.** Paisunud pildid, mis on ehitatud mitteusaldatud baasidest, kannavad tarbetuid haavatavusi ja aeglustavad kõike.
- **Kubernetes kõige jaoks.** Keerulise orkestreerija võtmine kasutusele käputäie lihtsate teenuste jaoks ostab keerukust ilma tuluta.
- **Ressursipiirangute ignoreerimine.** Ilma nõuete ja piiranguteta võib üks töökoormus oma naabreid näljutada või kokku jooksutada.
- **Pehme rentnikutugi vaenulikele töökoormustele.** Ainult nimeruumidele toetumine umbusaldavate rentnike isoleerimiseks on turbeintsident, mis ootab juhtumist.
- **Kogemata olekuga konteinerid.** Olulise oleku salvestamine ühekordsetesse konteineritesse viib andmekaotuseni ümberajastamisel.
- **Kulu pimedus.** Pilvekulu käsitlemine fikseeritud üldkuluna, mitte inseneeriaväljundina, viib põgenevate arveteni.
- **Teisaldatavuse teater.** Kõigist hallatud teenustest keeldumine teisaldatavuse säilitamiseks, mida organisatsioon iial tegelikult ei kasuta.

## Küpsusmudel

**Tase 1: algatamine.** Konteinereid kasutatakse ad hoc, kui üldse. Pildid ehitatakse käsitsi ja skaneerimata, juurutamine on käsitsi ja reaktiivne ning jagatud platvormi, kulunähtavust ega isolatsioonimudelit pole.

**Tase 2: arendamine.** Meeskonnad konteineriseerivad rakendusi ja võtavad kasutusele orkestreerija, kuid praktikad varieeruvad rühmade vahel. Pildi skaneerimine, ressursipiirangud ja allkirjastamine on ebajärjekindlad ning kulu ja mitme rentniku tuge ei valitseta süstemaatiliselt.

**Tase 3: standardimine.** Standardiseeritud platvorm on dokumenteeritud ja jõustatud üle organisatsiooni: karastatud baaspildid, allkirjastamis- ja skaneerimisvärav, nimeruumipõhine rentnikutugi kvootide ja võrgupoliitikaga, RBAC ja kulujaotus. Pilvenatiivsed ja kaheteistkümne teguri mustrid on oodatud norm, mitte kohalik valik.

**Tase 4: juhtimine.** Platvormi mõõdetakse ja kontrollitakse lähtetasemete vastu. Jälgite klastri kasutusmäära, karastatud baasist ehitatud töötavate piltide osa, paikamata kriitilisi haavatavusi, juurutuste sagedust ja muudatusrikke määra, väljatõrjumise ja kägistamise määrasid ning kulu meeskonna ja teenuse kohta eelarve vastu. Väravaid jõustatakse sellel tõendil: puuduvaid ressursipiiranguid ja allkirjastamata pilte lükatakse automaatselt tagasi ning standardist triiv käivitab tegevuse, mitte hoiatuse.

**Tase 5: orkestreerimine.** Platvorm on iseteenindusega ja isetervendav, lõimitud üle organisatsiooni ja kohanduv. FinOps mõõdab pidevalt mahutavuse õigeks ja nõuab tagasi, teisaldatav arhitektuur toetab hübriid- ja suveräänseid nõudeid ning platvorm paraneb pidevalt mõõdetud kasutusest, pensionistades ja asendades komponente, kui töökoormused, kulu ja riskipilt nihkuvad.

## Arutelumõtted

- Mis mastaabis lakkab Kubernetese kasutuselevõtt olemast keerukus iseenda pärast ja hakkab tasuma?
- Kus on õige piir pehme ja kõva mitme rentniku toe vahel teie töökoormuste jaoks?
- Kui palju peaksite investeerima mitme pilve teisaldatavusse versus sügavate hallatud teenuste tootlikkusse?
- Kuidas annate inseneridele päris kuluvastutuse, muutmata iga otsust eelarvelepinguks?
- Milline on teie valitsemismudel baaspiltide jaoks ja kes hooldab karastatud registrit?
- Kuidas suveräänsus- ja andmeasukohanõuded kujundavad teie platvormiarhitektuuri?

## Põhijäreldused

- Konteinerid standardivad pakendamist ja käitusaega; orkestreerimine standardib operatsioone mastaabis.
- Pildihügieen, see tähendab minimaalsed, kinnitatud, skaneeritud, allkirjastatud pildid, on aluseline turve.
- Kasutage natiivseid Kubernetese mustreid ja operaatoreid, mitte ehitage eritellimusorkestreerimist.
- Valige mitme rentniku tuge mudel tahtlikult selle põhjal, kui palju töökoormused üksteist usaldavad.
- Järgige kaheteistkümmet tegurit ja laiendage seda hajussüsteemide tegelikkusele, nagu osaline rike ja jälgitavus.
- Käsitlege kulu inseneeriaväljundina ja hallake seda pidevalt FinOpsi kaudu.

## Viited ja lisalugemine

- Adam Wiggins, *The Twelve-Factor App* (metoodika).
- Brendan Burns, Joe Beda ja Kelsey Hightower, *Kubernetes Up & Running*.
- Bilgin Ibryam ja Roland Huß, *Kubernetes Patterns*.
- Cornelia Davis, *Cloud Native Patterns*.
- J.R. Storment ja Mike Fuller, *Cloud FinOps*.
- Liz Rice, *Container Security*.
- Cloud Native Computing Foundation (CNCF), pilvenatiivse definitsioon ja maastik.
