# 7.9 Põhiandmete ja viiteandmete haldus

## Ülevaade ja motivatsioon

Küsige viielt süsteemilt, kui palju kliente organisatsioonil on, ja saate viis erinevat numbrit. Üks loeb e-posti aadresse, teine lepinguid, kolmas sisselogimisi ning kaks ei ole nõus, kas „Acme Corp“ ja „ACME Corporation“ on sama ettevõte. [Põhiandmete haldus](https://en.wikipedia.org/wiki/Master_data_management) (MDM) on distsipliin, mis ühitab põhiolemid, mida teie äri jagab, klient, toode, tarnija, töötaja, asukoht, üheks autoriteetseks versiooniks, mida iga süsteem saab usaldada.

Alustage oma andmete sorteerimisest kolme liiki, sest need vajavad erinevat kohtlemist. Põhiandmed kirjeldavad teie äri nimisõnu: inimesed, kohad ja asjad, millele viitavad paljud protsessid. Viiteandmed on kontrollitud sõnavara, mida need protsessid kasutavad: valuutakoodid, riigikoodid, mõõtühikute nimekirjad, tootekategooriad. Tehinguandmed salvestavad tegusõnu: tehtud tellimus, tehtud makse, saadetud saadetis. Põhi- ja viiteandmed on väiksema mahuga kui tehingud, kuid neile viidatakse kõikjal, seega saastab viga neis kõike allavoolu.

Selle valesti tegemise kulu on konkreetne. Kui sama klient on olemas nelja veidi erineva kirjena, saadate nelja kataloogi, te ei näe ühtegi väärt säilitamist suhet ja teie tulu-kliendi-kohta number on vaikselt vale. [Kuldne kirje](https://en.wikipedia.org/wiki/Single_source_of_truth), olemi ainus usaldatud versioon, mis on koostatud paljudest allikatest, on see, mis asendab need vastuolulised koopiad, nii et iga integratsioon lõpetab sama sobitamisprobleemi uuesti lahendamise.

Ettevõtete jaoks, kes ühitavad aastakümnete kasvu ja omandamiste käigus kogunenud süsteeme, on MDM vahe sidusa kliendivaate ja püsiva ühitamismaksu vahel. Valitsuse jaoks tõusevad panused: kodanik, kes ilmub kolme asutuse juures kolme erineva inimesena, võib jääda toetusest ilma, saada topeltmaksustatud või kaduda osakondade vahele. See peatükk täiendab andmestrateegiat ja valitsemist (peatükk 7.1), mis seab omandi ja poliitika; andmemodelleerimist ja semantilist kihti (peatükk 7.7), mis määratleb, mida olemid tähendavad; ning andmekvaliteeti ja jälgitavust (peatükk 7.8), mis hoiab kirjed aja jooksul puhtana.

## Põhiprintsiibid

- Sorteerige oma andmed põhi-, viite- ja tehinguandmeteks; igaüks vajab erinevat käsitlust.
- Üks kuldne kirje reaalse maailma olemi kohta, koostatud tahtlikult, mitte juhuslikult avastatud.
- Valige MDM-i arhitektuuristiil oma kontrolli- ja viivitusvajaduste järgi, mitte moe järgi.
- Sobitamine ja ellujäämine on ärireeglid, seega kirjutage need üles ja laske haldureil neid häälestada.
- Viiteandmed on jagatud sõnavara; versioonige ja avaldage see nagu API.
- Valitsemine ja haldurlus on MDM-i mootor; tarkvara on ainult tööriist.
- Levitage kuldseid kirjeid sündmustena, et allavoolu süsteemid püsiksid sünkroonis, mitte aegunud.
- Mõõtke MDM-i paranenud otsuste ja eemaldatud duplikaatide, mitte laaditud kirjete järgi.

## Soovitused

### Klassifitseerige esmalt põhi-, viite- ja tehinguandmed

Te ei saa hallata seda, mida te pole sorteerinud, seega alustage oma andmevaldkondade klassifitseerimisest. Kasulik test põhiandmete jaoks on, kas vale väärtus levib: kui üks halb aadress lainetab läbi arveldamise, tarnimise ja õiguslike teadete, vaatate põhiandmeid. See juhib teie investeeringut: ehitate sobitamismootori kliendiolemile, mitte tellimusridadele. Nimetage valdkonnad selgesõnaliselt, järjestage need selle järgi, kui palju valu nende dubleerimine põhjustab, ja alustage ühest või kahest, mis kõige rohkem haiget teevad, tavaliselt klient ja toode, sest need puudutavad otse tulu.

### Valige MDM-i arhitektuuristiil tahtlikult

On neli levinud arhitektuuristiili ja õige sõltub sellest, kui palju autoriteeti saate tsentraliseerida ja kui kiiresti muudatused peavad levima. Registristiil jätab andmed allikasüsteemidesse ja ehitab ainult sobitatud identifikaatorite indeksi, nii et see saab vastata „need viis kirjet on sama klient“ ühtegi andmeid liigutamata; see on odav ja madala riskiga, kuid kirjutuskaitstud, seega ei saa see allikaid parandada. Konsolideerimisstiil tõmbab koopiad keskusesse ja ühendab need aruandluse jaoks kuldseteks kirjeteks, kuid ei suru parandusi tagasi, nii et allikad jäävad räpaseks. Kooseksisteerimisstiil läheb kaugemale: see sünkroonib puhastatud väärtused tagasi allikasüsteemidesse, nii et allikad paranevad aja jooksul, tegutsedes samal ajal sõltumatult. Tsentraliseeritud või tehingukeskuse stiil teeb MDM-i keskuse enda kirjesüsteemiks, kus olemid luuakse ja redigeeritakse otse ning iga teine süsteem tarbib sellest; see annab tugevaima järjepidevuse ja kontrolli ning on kõige raskem omaks võtta, sest see muudab, kus töö toimub. Paljud organisatsioonid liiguvad registrilt, mis tõestab väärtust, kooseksisteerimise poole, kui usaldus kasvab, ja käitavad rohkem kui ühte stiili erinevates valdkondades.

### Sobitage, ühendage ja seadke ellujäämisreeglid selgesõnaliselt

MDM-i süda on otsustamine, millal kaks kirjet kirjeldavad sama reaalse maailma asja. See on [kirjete sidumine](https://en.wikipedia.org/wiki/Record_linkage), harva nii lihtne kui täpne võtmesobitus, sest päris andmed on täis kirjavigu, lühendeid ja puuduvaid välju. Deterministlik sobitamine kasutab täpseid reegleid valitud väljadel (sama maksukood või sama e-post pluss postiindeks). Tõenäosuslik sobitamine skoorib sarnasust paljude väljade üle, kasutades [ligikaudset sõnesobitust](https://en.wikipedia.org/wiki/Approximate_string_matching) ja kaalusid, nii et „Bob Smith, 12 Main St“ ja „Robert Smith, 12 Main Street“ saab hinnata tõenäoliseks sobivuseks üle läve. Otsustamist, millised kirjed viitavad samale olemile, nimetatakse identiteedi lahendamiseks ja see annab jõudu kõigele kliendivaadetest pettuse tuvastamiseni.

Kui kirjed sobivad, peate otsustama, millised väärtused kuldsesse kirjesse ellu jäävad. Need ellujäämisreeglid on äriloogika, seega tehke need selgesõnaliseks: eelistage telefoninumbri puhul kõige hiljutisemat väärtust, aadressi puhul kõige täielikumat väärtust, juriidilise nime puhul kõige usaldusväärsemat allikat. Seadke lävevahemik, kus sobivused ühendatakse automaatselt, madalam vahemik, kus need lükatakse automaatselt tagasi, ja keskmine vahemik, kus otsustab inimene, mis on koht, kus haldurlus elab. Hoidke iga ühendamine pööratavana ja logituna, sest vale ühendamine, mis sulatab kokku kaks päris klienti, on hullem kui möödalaskmine.

### Käsitlege viiteandmeid versioonitud jagatud sõnavarana

Viiteandmed on jagatud sõnavara, mida teie süsteemid räägivad, ja sõnavara, mis triivib, põhjustab vaikset ebakõla: kui üks süsteem kasutab ISO riigikoodi „GB“ ja teine „UK“, liitmised ebaõnnestuvad ja arvud lahknevad. Hoidke iga viitenimekirja ühes valitsetud kohas, avaldage see iga tarbija jaoks ja, otsustavalt, versioonige see. Koode lisatakse, pensionistatakse, jagatakse ja ühendatakse aja jooksul ning kui kirjutate nimekirja kohapeal üle, rikute ajaloolised aruanded, mis olid vanade koodide all õiged.

Käsitlege viiteandmekogumit nagu API-t lepinguga. Avaldage see jõustumiskuupäevadega, nii et tarbija saab küsida „millised olid kehtivad piirkonnakoodid sellel kuupäeval“, hoidke pensionistatud koode, mitte kustutage neid, ja salvestage vastendus, kui kood muudab tähendust. Eelistage tunnustatud väliseid standardeid, kus need on olemas, näiteks ISO riigi- ja valuutakoodid, sest standardid annavad teile koostalitlusvõime tasuta ja ühenduvad peatüki 3.8 avatud standardite distsipliiniga.

### Modelleerige hierarhiaid ja seoseid, mitte ainult lamedaid kirjeid

Põhiandmed ei ole sõltumatute ridade hunnik; see on seoste võrk. Klient kuulub leibkonda ja ettevõtte emaettevõttesse. Toode koondub kategooriasse ja brändi. Need hierarhiad kannavad päris ärilist tähendust: koondage müük emaettevõtte järgi ja pilt muutub täielikult võrreldes üksikute kontode järgi koondamisega. Modelleerige need seosed selgesõnaliselt, et tarbijad läbiksid neid järjepidevalt, mitte et iga meeskond leiutaks oma koondi.

Jälgige juhtu, kus üks olem vajab korraga mitut hierarhiat. Toode võib koonduda ühel viisil rahanduse jaoks ja teisel kaubanduse jaoks ning mõlemad on õiguspärased, seega toetage mitut nimetatud hierarhiat, mitte sundige ühte tõelist puud. Valdkondadevahelised seosed loevad samuti, näiteks milline tarnija millist toodet pakub.

### Ühendage kuldsed kirjed semantilise kihi ja andmekvaliteediga

Kuldsed kirjed, mida MDM toodab, on usaldusväärsed olemid, millele peatüki 7.7 semantiline kiht viitab, kui see mõõdikuid määratleb: „aktiivsed kliendid“ tähendab midagi ainult siis, kui „klient“ on üheselt mõistetav. Söötke oma kuldsed kirjed semantilisse kihti, et iga mõõdik loeks samu dubleerimisest vabastatud, lahendatud olemeid.

MDM ja andmekvaliteet (peatükk 7.8) on sama mündi kaks külge: kvaliteedikontrollid tuvastavad duplikaadid, nullid ja vormingurikkumised, mida MDM seejärel lahendab, ja MDM-i sobitamine toob esile kvaliteediprobleeme, mida kontrollid kahe silma vahele jätsid. Käitage pidevat kvaliteedijälgimist spetsiaalselt oma põhiandmetel: duplikaatide määrad, sobivuse kindluse jaotused, võtmeväljade täielikkus ja ülevaatusjärjekorra suurus, nii et triiv ilmneb enne, kui tarbijad seda näevad.

### Levitage kuldseid kirjeid sündmuste kaudu

Kuldne kirje, mida ükski allavoolu süsteem ei näe, ei aita kedagi. Tugevaim muster on sündmusjuhitud levitamine: kui olem luuakse, ühendatakse või parandatakse, avaldab MDM-i keskus muudatussündmuse ja tellijad süsteemid uuendavad oma kohalikku koopiat. See toetub [sündmusjuhitud arhitektuurile](https://en.wikipedia.org/wiki/Event-driven_architecture) ja peatüki 7.2 voogedastusmustritele, hoides kümneid süsteeme järjepidevatena ilma habraste öiste partiisünkroonideta, mis jätavad kõik päeva võrra aegunuks.

Avaldage sündmused piisava kontekstiga, et need oleksid kasulikud: olemi identifikaator, mis muutus, uued ellujäänud väärtused ja versioon, et tarbijad saaksid uuendusi järjestada ja märgata neid, mis neil vahele jäid. Tehke tarbijad idempotentseks, et sündmuse taasesitamine kahju ei tee, ja pakkuge API-t süsteemidele, mis ei saa tellida. Põhimõte andmearhitektuurist ja salvestusest (peatükk 3.4) kehtib: kavandage kuldne kirje voolama, sest see, mida keegi ei tarbi, on lihtsalt kallis arvutustabel.

### Määrake haldurlus ja valitsemine enne tööriistu

MDM ebaõnnestub tehnoloogiaprojektina ja õnnestub valitsemisprojektina. Kriitiline roll on [andmehaldur](https://en.wikipedia.org/wiki/Data_steward), inimene, kes vastutab konkreetse valdkonna kvaliteedi ja reeglite eest, kes lahendab ebaselged sobivused, häälestab ellujäämisreegleid ja vahendab, kui kaks osakonda on eri meelt, mida „tarnija“ tähendab. Haldurid on tavaliselt ärinimesed sügavate valdkonnateadmistega, mitte insenerid, ja nad vajavad päris volitust ning eraldatud aega, sest osaajaline haldurlus ilma mandaadita toodab täpselt seda triivi, mida MDM pidi peatama.

Mähkige haldurid peatüki 7.1 valitsemisstruktuuridesse: andmeomanik, kes vastutab iga valdkonna eest, nõukogu valdkondadevaheliste vaidluste lahendamiseks ja selged poliitikad selle kohta, kes tohib põhikirjeid luua või ühendada. Dokumenteerige otsused, sest kliendi sobitamise reeglid on institutsionaalne teadmine, mis peab töötajate vahetumise üle elama. Tööriistad teenindavad valitsemist; MDM-platvormi ostmine enne haldurite nimetamist on mootori ostmine ilma juhita.

## Kompromissid: plussid ja miinused

| MDM-i stiil | Plussid | Miinused |
|---|---|---|
| Register (ainult indeks) | Odav, madal risk, allikad puutumata | Kirjutuskaitstud; ei saa allikaandmeid parandada |
| Konsolideerimine (kesksed koopiad) | Puhtad kirjed analüütika jaoks kiiresti | Allikad jäävad räpaseks; tagasikirjutust pole |
| Kooseksisteerimine (sünkroonimine allikatesse tagasi) | Allikad paranevad; tasakaalustatud kontroll | Rohkem integratsiooni; sünkroonikonfliktid hallata |
| Tsentraliseeritud / tehingukeskus | Tugevaim järjepidevus ja kontroll | Kõrgeim kulu; muudab, kus töö toimub |
| Deterministlik sobitamine | Ennustatav, selgitatav, auditeeritav | Jätab märkamata kirjavead, variandid ja räpased andmed |
| Tõenäosuslik sobitamine | Tabab päris maailma varieeruvust | Vajab häälestamist; valed ühendamised, kui hoolimatu |

MDM-i keskne pinge on kontroll versus häirimine. Stiilid, mis annavad kõige puhtamad, järjepidevamad andmed (kooseksisteerimine ja tsentraliseeritud keskused), on just need, mis sekkuvad kõige rohkem allikasüsteemide ja nende omanike töösse, ning see sekkumine on koht, kus MDM-programmid toppavad. Pragmaatiline tee on teenida usaldust madala riskiga stiiliga ja liikuda tugevama kontrolli poole ainult seal, kus äriline põhjendus on selge. Sobitamise kompromiss jookseb paralleelselt: deterministlikud reeglid on auditeeritavad, kuid hapraks, tõenäosuslik skoorimine on võimas, kuid nõuab haldurlust ja taluvust aeg-ajalt vale ühendamise suhtes. Enamik küpseid programme segab mõlemat.

## Küsimused meeskonnaga arutamiseks

1. **Millised põhiandmete valdkonnad tegelikult meile valu tekitavad ja kas oleme need kulu järgi järjestanud, mitte käsitlenud kõiki korraga?** Paljud MDM-i programmid kukuvad oma ambitsiooni all kokku, püüdes valdada iga ettevõtte olemit korraga ja andes kaks aastat mitte midagi. Tootlik käik on leida üks või kaks valdkonda, kus dubleerimine ja konflikt maksavad teile päris raha või usaldust, tavaliselt klient või toode, ja see kulu kvantifitseerida: raisatud postitused, ühitamistunnid, valed tulunumbrid, auditileiud. Tooge konkreetseid näiteid sama olemi ilmumisest mitmel viisil üle teie süsteemide ja laske sellel järjestusel öelda, kust alustada, sest kitsas, mõõdetav võit ehitab usaldusväärsuse, mida vajate laienemiseks.

2. **Kes omab iga põhiandmete valdkonda ja kas meie haldureil on volitus ja aeg tööd tegelikult teha?** MDM-i tööriistad ilma volitatud haldurluseta on auto ilma juhita ja kõige tavalisem rikkerežiim on halduri nimetamine slaidil, andes neile samal ajal ei päris mandaati ega eraldatud tunde. Inimesed, kes lahendavad ebaselged sobivused ja lahendavad vaidlusi „mis loeb kliendiks“, vajavad valdkonnaekspertiisi, otsustusvolitust ja kaitstud aega. Tooge oma organisatsioonikaart ja küsige oma tippvaldkonna kohta, kes täpselt otsustab, kui kaks kirjet on sama isik, ja kes vahendab, kui müük ja rahandus on eri meelt. Kui te ei oska seda inimest nimetada ja nende eraldatud aega osutada, olete leidnud lünga, mis programmi uputab.

3. **Kui ühendame kaks kirjet kuldseks kirjeks, kas saame otsust selgitada ja tagasi pöörata ning kust ellujäänud väärtused tulevad?** Ellujäämisreeglid on äriloogika, mida enamik meeskondi pole kunagi kirja pannud, mis tähendab, et ühendamised toimuvad laadimisjärjekorra või tööriista vaikeväärtuste juhuse tõttu, ja vale ühendamist, mis sulatab kokku kaks päris klienti, on valus lahti harutada. Tooge päris ühendatud kirje ja jälgige iga ellujäänud välja allikani ja reegli juurde: miks see aadress, miks see nimi, miks see telefoninumber. Kinnitage, et iga ühendamine on logitud ja pööratav ning et ebakindlate sobivuste keskmine vahemik läheb inimesele, mitte ei ühendata automaatselt. Kui te ei saa konkreetset kuldset kirjet selgitada, ei saa teie haldurid seda kaitsta audiitori või ülekohut kannatanud kliendi ees.

4. **Milline MDM-i arhitektuuristiil sobib iga valdkonnaga, mida plaanime valdada, ja kas saame seda valikut kaitsta allikasüsteemi omanikele tekitatava häirimise vastu?** Stiil, mille valite, otsustab, kui palju saate andmeid puhastada ja kui palju sekkute meeskondade töösse, kes allikaid omavad, ning valik moe või tarnija pakkumise, mitte kontrolli-versus-häirimise reaalsuse järgi on see, kuidas programmid poolel teel toppavad. Register tõestab väärtust odavalt, kuid ei paranda kunagi allikat; tsentraliseeritud keskus annab tugevaima järjepidevuse, kuid nihutab, kus kirjeid luuakse, mis on organisatsiooniline muutus, mis on maskeeritud tehniliseks. Tooge iga kandidaatvaldkonna kohta aus lugemine, kui palju autoriteeti teil allikaomanike üle tegelikult on, kui värsked peavad allavoolu koopiad olema ja mida tagasikirjutus olemasolevates töövoogudes rikuks. Ettevõtte ja valitsuse keskkondades lisage kirjesüsteemi liigutamise migratsiooni- ja muutusehalduskulu, sest meeskonnad, kelle igapäevatöö liigub, panevad vastu keskusele, millega nendega ei konsulteeritud, ning toppavad kooseksisteerimise juurutus on kallim kui tagasihoidlik register, mis tarnitakse.

5. **Kuidas häälestame sobitamislävendeid ja kas oleme kokku leppinud, millist valeühendamiste ja mööda lastud sobivuste määra saame iga valdkonna puhul taluda?** Iga tõenäosuslik sobitamismootor vahetab valed ühendamised (kahe päris olemi sulatamine) mööda lastud sobivuste vastu (ühe olemi jätmine lõhestatuks) ja tasakaal on äriotsus, mitte vaikeväärtus, mille keegi tööriistas jättis. Seadke automaatse ühendamise ja automaatse tagasilükkamise vahemikud liiga laiaks ja rikute kuldseid kirjeid vaikselt; seadke need liiga kitsaks ja inimülevaatuse järjekord kasvab kiiremini, kui haldurid seda tühjendada jõuavad. Tooge praegune kindluse jaotus, ülevaatusjärjekorra suurus ja vanus ning mõlemat liiki vigade näidised, et ruum näeks iga suuna päris kulu. Valitsuse identiteedivaldkonnas kalduge tugevalt mööda lastud sobivuste ja inimülevaatuse poole, sest vale ühendamine võib jätta kellegi toetusest ilma või paljastada ühe kodaniku andmed teisele ning selle vea apellatsiooni- ja auditikulu kääbustab duplikaadi kulu, mille haldur järgmisel nädalal lahendab.

6. **Kuidas allavoolu süsteemid saavad teada, et kuldne kirje muutus, ja kui aegunud võib igaüks olla, enne kui otsus läheb valesti?** Täiuslikult lahendatud kuldne kirje, mida ükski süsteem ei tarbi, on kallis arvutustabel ning levitusmehhanism, olgu see muudatussündmused, tellimus-API või öine partii, seab vaikselt, kui ajakohane on iga sõltuv otsus. Sündmusjuhitud levitamine hoiab kümneid tarbijaid peaaegu reaalajas, kuid nõuab idempotentseid tarbijaid ja versioonitud sündmusi; öine sünkroon on lihtsam, kuid jätab kõik päeva võrra aegunuks, mis võib turundusnimekirja jaoks olla korras ja pettuse kontrolli jaoks ohtlik. Tooge tarbivate süsteemide loetelu, värskus, mida igaüks tegelikult vajab, ja kuidas tarbija, kes uuenduse maha magab, täna taastub. Suure või avaliku organisatsiooni jaoks nimetage, kes omab nende sündmuste lepingut ja kuidas tellija avastab kadunud sõnumi, sest olemi muudatus, mis ei jõua vaikselt ühe asutuseni, loob taas just selle killustatuse, mille eemaldamiseks MDM rahastati.

## Sektori vaade

**Idufirma.** Käputäie inseneride ja ilma stardirajata ärge ostke MDM-platvormi. Valdage üht olemit, mis teie numbreid rikub, tavaliselt klient, mis on dubleeritud iseteenindus- ja müügikanalis, sobitamistööga lahtris, mida juba käitate, ja ühe inimesega, kes ebakindlaid sobivusi iganädalaselt üle vaatab. Hoidke iga ühendamine logituna ja pööratavana, et halb reegel maksaks pärastlõuna, mitte kliendisuhte, ning vaadake raskemate tööriistade juurde tagasi alles siis, kui käsitsi ülevaatusjärjekord kasvab ühest ülevaatajast välja.

**Väikeettevõte.** Teil pole andmehaldurit ja kitsas eelarve, seega käsitlege seda ostmise-mitte-ehitamise otsusena ja toetuge standarditele, mille saate tasuta. Eelistage tööriistu, mis juba dubleerimist kontaktidest eemaldavad ja räägivad ISO riigi- ja valuutakoode, mitte eritellimuskeskust, mida te hooldada ei saa, ning valige üks valdkond, tavaliselt kliendid või tooted, kus duplikaadid maksavad teile päris raha. Määrake vastutus nimetatud omanikule, isegi kui see on murdosa ühe inimese nädalast, sest sõnavara, mis triivib, kui keegi ei vaata, on see, mis vaikselt teie aruandeid rikub.

**Suurettevõte.** Tosina omandamiste käigus kogunenud ERP- ja CRM-süsteemi üle on töö portfelli valitsemine: järjestage valdkonnad nende dubleerimise kulu järgi, püstitage volitatud haldurid ärisse ning standardiseerige ellujäämisreeglid ja viiteandmete versioonimine, et rühmad lõpetaksid sama sobitamisprobleemi uuesti lahendamise. Eelarvestage integratsiooni- ja püsiv haldurluskulu selgesõnaliselt, levitage kuldseid kirjeid versioonitud sündmustena, et allikad aja jooksul paraneksid, ning hallake MDM-i mõõdetud programmina duplikaatide määrade ja ülevaatusjärjekorra mõõdikutega, mitte ühekordse puhastusena.

**Riigisektor.** Hankereeglid, range andmejagamise õigus ja avalik vastutus kujundavad iga valiku. Võtmestage isikuolem valitsetud riikliku identifikaatoriga, versioonige viiteandmed jõustumiskuupäeva järgi, et ajaloolised kirjed jääksid õigeks, ning tehke identiteedi lahendamine tahtlikult konservatiivseks: ebakindlad sobivused lähevad koolitatud haldureile, mitte kunagi automaatsetele ühendamistele, sest vale ühendamine võib jätta kellegi toetusest ilma või lekitada ühe kodaniku andmed teisele. Logige iga sobivus auditi ja apellatsiooni jaoks, nõudke tarnijatelt andmete teisaldatavust ja avalikustatud sobitamisloogikat ning hoidke kogu võimekus avaliku sektori juba kohustatud koostalitlusstandardite sees.

## Näited

**Idufirma.** Kiiresti kasvav tarkvaraettevõte müüb nii iseteeninduse registreerumise kui ka müügimeeskonna kaudu ja need kaks kanalit loovad sama kliendi kaks korda veidi erinevate ettevõttenimedega. Tulu konto kohta näeb vale välja ja müügimeeskond kutsub olemasolevaid kasutajaid jätkuvalt külmalt. Raske platvormi ostmise asemel alustavad nad kerge registriga: sobitamistöö nende andmelaos, mis seob kirjeid e-posti domeeni ja normaliseeritud ettevõttenime järgi, ühe osaajalise haldurga, kes ebakindlaid sobivusi iganädalaselt üle vaatab. See maksab vähe, parandab aruandlusvea ja tõestab väärtust, mis õigustab suuremat investeeringut, kui nad kasvavad.

**Suurettevõte.** Ülemaailmsel tootjal on kasvamise käigus omandamistest kogunenud tosin ERP- ja CRM-süsteemi, igaühel oma tarnijakirjed, nii et sama tarnija ilmub viieteist viisil ja ettevõte ei saa läbi rääkida ühe ostjana ega näha oma tegelikku kulutust. See püstitab kooseksisteerimisstiilis MDM-i keskuse tarnija- ja tootevaldkondade jaoks, kasutades deterministlikku sobitamist maksu- ja registreerimisidentifikaatoritel pluss tõenäosuslikku skoorimist nimedel ja aadressidel. Nimetatud haldurid hanges häälestavad ellujäämisreegleid ja töötavad ülevaatusjärjekorda ning kuldsed kirjed avaldatakse muudatussündmustena, mis voolavad tagasi igasse ERP-sse, nii et puhastatud andmed parandavad allikaid. Konsolideeritud kulutuse nähtavus avab paremad lepingutingimused ja ühitamismaks, mis tarbis rahandust iga kvartal, langeb järsult.

**Riigisektor.** Riik tahab, et asutused käsitleksid kodanikku ühe isikuna, mitte võõrana igal letil, austades samal ajal ranget õiguslikku andmejagamise piiri. See ehitab tsentraliseeritud põhiandmete keskuse isikuolemile, võtmestatud valitsetud riikliku identifikaatoriga, viiteandmed on versioonitud jõustumiskuupäeva järgi, et ajaloolised kirjed jääksid õigeks. Identiteedi lahendamine on tahtlikult konservatiivne: ebakindlad sobivused lähevad koolitatud haldureile, mitte automaatsetele ühendamistele, sest vale ühendamine võiks jätta kellegi toetusest ilma või paljastada tema andmed, ja iga sobivus logitakse auditi ja apellatsiooni jaoks. Tulu on vähem dubleeritud kirjeid, vähem pettust lõhestatud identiteetidest ja kodanik, kes ei pea igal uksel tõestama, kes ta on, peatüki 3.8 koostalitlusstandardite piires.

## Ärikaalutlused: motivatsioon, ROI ja TCO

MDM-i tulu tuleb maksu eemaldamisest, mida enamik organisatsioone maksab seda nimetamata. Dubleeritud ja vastuolulised kirjed maksavad raha ilmselgetel viisidel (raisatud turundus sama inimese juures viis korda, tarneviga aegunud aadresside tõttu, mahaläinud mahuallahindlused) ja vähem ilmselgetel (analüütikud ühitavad arve, juhid otsustavad vaikselt valede numbrite põhjal, audiitorid arveldavad tunde, et harutada lahti, milline kirje on päris). Konsolideeritud tarnijavaade tasub sageli kogu programmi ära ainuüksi paremate lepingutingimuste kaudu.

Omamise kogukulul on kolm osa: platvorm või ehitus, integratsioon allikate ja tarbijatega ning aja jooksul suurim, jätkuv haldurlus. Integratsioonikulu on lihtne alahinnata, sest tosina vananeva allikasüsteemi ühendamine on koht, kus MDM-i programmid veritsevad ajakava ja eelarvet, ning haldurluskulu on lihtne unustada, sest see on püsiv tegevuskulu, mitte ühekordne ehitus. Juhtkonnale juhtumi esitamiseks siduge MDM numbritega, mida nad juba jälgivad: tulu täpsus, turunduse tõhusus, hankekokkuhoid, auditikulu ja regulatiivne risk, seejärel alustage kitsalt ja laske mõõdetud võidul ühes kõrge valuga valdkonnas laienemist rahastada.

## Antimustrid ja lõksud

- **Ookeani keetmise ulatus:** kõigi valdkondade valdamine korraga, mitte midagi aastaid andmine ja sponsorluse kaotamine enne esimest võitu.
- **Tööriistad enne valitsemist:** MDM-platvormi ostmine enne haldurite ja omanike nimetamist, nii et mootoril pole juhti.
- **Osaajalised haldurid ilma volituseta:** halduri määramine slaidil, andmata päris mandaati ega kaitstud aega.
- **Vaikne ellujäämine:** kirjete ühendamine tööriista vaikeväärtuse või laadimisjärjekorra järgi, ilma kirjalike reegliteta ja ilma viisita kuldset kirjet selgitada.
- **Pöördumatud ühendamised:** ebakindlate sobivuste automaatne ühendamine ilma tagasivõtmiseta, nii et kahe päris olemi vale sulatamine muutub püsivaks kahjuks.
- **Viiteandmed kohapeal üle kirjutatud:** koodinimekirjade redigeerimine versioonimata, rikkudes iga ajaloolise aruande, mis oli vanade koodide all õige.
- **Kuldsed kirjed, mida keegi ei tarbi:** puhta keskuse ehitamine, mida ükski allavoolu süsteem ei telli, nii et puhtad andmed ei jõua kunagi otsusteni.
- **Standardkoodide uuesti leiutamine:** oma riigi- või valuutanimekirjade vermimine, kui ISO standardid on olemas, ja koostalitlusvõime kaotamine põhjuseta.

## Küpsusmudel

- **Tase 1, algatamine:** Põhi- ja viiteandmed on haldamata. Sama olem eksisteerib palju kordi ilma autoriteetse versioonita, koodinimekirjad lahknevad, sobitamine on käsitsi ja reaktiivne ning keegi ei oma probleemi, nii et põhiolemite arvud on vastuolus ja keegi ei oska öelda, milline on õige.
- **Tase 2, arendamine:** Võtmevaldkonnad on tunnustatud ja keegi eemaldab neist dubleerimist, sageli laos aruandluse jaoks. Põhiline deterministlik sobitamine on olemas, viitenimekirjad on kogutud ja käputäis inimesi tegutseb mitteametlike haldureina, kuid praktika varieerub meeskonniti, allikad jäävad räpaseks ja reeglid elavad inimeste peades, mitte paberil.
- **Tase 3, standardimine:** MDM on valitsetud programm, mida rakendatakse organisatsioonis järjepidevalt. Põhivaldkondadel on nimetatud omanikud ja volitatud haldurid, sobitamise ja ellujäämise reeglid on dokumenteeritud ja jõustatud, kuldsed kirjed toodetakse ja levitatakse tarbijatele ning viiteandmed on versioonitud ja avaldatud jõustumiskuupäevadega nagu API.
- **Tase 4, juhtimine:** Programmi mõõdetakse ja kontrollitakse lähtetasemete vastu. Duplikaatide määrasid, sobivuse kindluse jaotusi, valeühendamiste ja mööda lastud sobivuste määrasid, võtmeväljade täielikkust ning ülevaatusjärjekorra suurust ja vanust jälgitakse mõõdikutena; lävendeid häälestatakse nende numbrite, mitte tunde järgi; ja MDM-i väärtus (tulu täpsus, hankekokkuhoid, ülevaatuskulu) kvantifitseeritakse ja raporteeritakse omanikele kindla rütmiga.
- **Tase 5, orkestreerimine:** Kuldsed kirjed voolavad versioonitud sündmustena peaaegu reaalajas, toidavad semantilist kihti ja neid usaldatakse üle organisatsiooni. Sobitamist täiustatakse pidevalt mõõdetud tulemuste vastu, valdamine laieneb uutele valdkondadele korratava võimekusena ning MDM on lõimitud valitsemise ja riskiplaneerimisega, nii et programm kohandub, kui allikad, standardid ja olemimaastik nihkuvad.

## Arutelumõtted

1. Kui kaks teie süsteemi on eri meelt, kui palju kliente teil on, milline on õige ja kuidas te seda tõestaksite?
2. Milline põhiandmete valdkond annaks suurima mõõdetava võidu, kui seda esmalt valdada, ja mis see võit väärt on?
3. Kus aitaks tõenäosuslik sobitamine teid täna ja kas olete rahul aeg-ajalt vale ühendamisega, mida see tähendab?
4. Kuidas versioonite oma viiteandmeid ja mis teie ajaloolistes aruannetes katki läheb, kui kood muudab tähendust?
5. Kes on teie kõige olulisema olemi nimetatud haldur ja kas tal on volitus ning aeg tööd tegelikult teha?
6. Kui kuldne kirje muutub, kuidas teie allavoolu süsteemid sellest teada saavad ja kui aegunud võivad nad olla, enne kui see haiget teeb?

## Põhijäreldused

- Sorteerige oma andmed põhi-, viite- ja tehinguandmeteks; investeerige sobitamisse ja valitsemisse seal, kus dubleerimine kõige rohkem maksab.
- Tootke üks kuldne kirje reaalse maailma olemi kohta, koostatud selgesõnaliste, pööratavate, logitud ellujäämisreeglitega.
- Valige MDM-i arhitektuuristiil (register, konsolideerimine, kooseksisteerimine või tsentraliseeritud keskus), et see sobiks teie isuga kontrolli ja häirimise suhtes.
- Käsitlege viiteandmeid versioonitud jagatud sõnavarana, eelistage tunnustatud standardeid ja ärge iial kirjutage koodinimekirju kohapeal üle.
- MDM õnnestub valitsemise ja haldurluse, mitte tööriistade abil; levitage kuldseid kirjeid sündmustena ja mõõtke programmi paranenud otsuste järgi.

## Viited ja lisalugemine

- David Loshin, *Master Data Management*
- Alex Berson ja Larry Dubov, *Master Data Management and Data Governance*
- Dan Power, *The Definitive Guide to Master Data Management*
- John Talburt, *Entity Resolution and Information Quality*
- Peter Christen, *Data Matching: Concepts and Techniques for Record Linkage, Entity Resolution, and Duplicate Detection*
- Ivan P. Fellegi ja Alan B. Sunter, "A Theory for Record Linkage," *Journal of the American Statistical Association*
- DAMA International, *DAMA-DMBOK: Data Management Body of Knowledge*
- Ralph Kimball ja Margy Ross, *The Data Warehouse Toolkit*
