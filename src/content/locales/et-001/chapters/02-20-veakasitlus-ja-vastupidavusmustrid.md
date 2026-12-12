# 2.20 Veakäsitlus ja vastupidavusmustrid

## Ülevaade ja motivatsioon

Iga programm, mille kirjutate, ebaõnnestub. Ketas täitub, võrk kukub, teenus ületab ajalõpu, kutsuja edastab prügi, sõltuvus tagastab midagi, mida dokumentatsioon kunagi ei maininud. Küsimus pole kunagi, kas rike juhtub; küsimus on, kas kood kohtub selle rikkega plaaniga või üllatusega. Veakäsitlus on käsitöö otsustada rida-realt ja funktsioon-funktsioonilt, mida kood teeb, kui maailm koostööd ei tee. See on konstrueerimise kõige vähem glamuurne osa ja osa, mis otsustab rohkem kui ükski funktsioon, kas inimesed usaldavad teie süsteemi.

See peatükk räägib vastupidavusest koodi ja komponendi tasandil: valikutest funktsiooni, mooduli või API sees. See täiendab peatükki 3.5, mis käsitleb vastupidavust süsteemi tasandil (koormusjaotus, replikeerimine, tõrkesiire teenuste vahel). Peatükk 3.5 hoiab kogu platvormi püsti, kui piirkond pimedaks läheb; see peatükk takistab üksikut päringut rikkumast andmeid või kadumast jäljetult. Need kaks tugevdavad üksteist. Arhitektuuri kaitselüliti loeb vähe, kui selle taga olev kood neelab erandeid, ja kaitsev funktsioon ei päästa, kui ümbritseval süsteemil pole liiasust. See peatükk ehitab ka peatükile 2.9 (tarkvara konstrueerimine), kus vigade käsitlemine oli üks distsipliin paljudest; siin saab sellest kogu teema.

Suurtele meeskondadele on auhind järjepidevus. Kui sajad insenerid käsitlevad vigu sadadel eri viisidel, muutub iga teenus mõistatuseks ja iga intsident väljakaevamiseks. Suurettevõtte keskkonnas tõstab see ebajärjekindlus iga auditi ja iga lõimimise kulu. Riiklikes ja muudes suure panusega süsteemides on panused teravamad: korrektsus, turvaline ebaõnnestumine ja selge auditirada pole hiljem lisatavad funktsioonid, vaid omadused, mis süsteemil peavad olema esimesest commit'ist. Toetuste süsteem, mis vaikselt valesti arvutab, või registrisüsteem, mis kaotab rikke seda logimata, pole lihtsalt vigane. See on ebausaldusväärne viisil, mis õõnestab selle taga olevat institutsiooni.

## Põhiprintsiibid

- Eristage vigu (error), rikkeid (fault) ja tõrkeid (failure) ning käsitlege igaüht õigel kihil.
- Valige kiire ebaõnnestumine (fail-fast) või turvaline ebaõnnestumine (fail-safe) teadlikult, konteksti kaupa, mitte kunagi juhuslikult.
- Tehke iga funktsiooni ja API veakäsitluse leping selgeks ja ausaks.
- Valideerige piiridel; usaldage nende sees; kaitske ilma paranoiata.
- Ärge kunagi neelake viga vaikselt; tooge see esile, mähkige see või käsitlege teadlikult.
- Tehke korduskatsed turvaliseks idempotentsuse, ajalõppude, taganemise ja värinaga.
- Andke veateele sama palju kavandamistähelepanu kui õnnelikule teele.

## Soovitused

### Eristage vigu, rikkeid ja tõrkeid

Lohakas sõnavara toodab lohakat käsitlust, seega alustage selgetest mõistetest. Rike (fault) on süsteemi puudus: viga koodis, halb konfiguratsioon, maas olev sõltuvus. Viga (error) on vale sisemine olek, mille rike tekitab: null seal, kus peaks olema väärtus, saldo, mis enam ei ühti. Tõrge (failure) on see, mida näeb väline vaatleja: päring tagastab vale vastuse või ei vasta üldse. Üks rike võib põhjustada palju vigu ja paljud vead saab tabada enne, kui ükski muutub nähtavaks tõrkeks. Veakäsitluse kogu mõte on see ahel katkestada, tabada viga enne, kui see muutub kasutaja või audiitori kogetavaks tõrkeks.

See sõnavara ütleb ka, kus tegutseda. Rikkeid käsitletakse ülevaatuses, testimises ja konfiguratsioonis. Vigu käsitletakse käitusajal selle peatüki mustritega. Tõrkeid käsitletakse jälgitavusega (peatükk 9.2) ja peatüki 3.5 süsteemitaseme vastupidavusega. Kui meeskond jagab neid sõnu, muutuvad intsidentide ülevaatused teravamaks: saate täpselt öelda, kus ahel oleks pidanud katkema ja ei katkenud, selle asemel et vaielda, mis „viga“ oli.

### Valige kiire või turvaline ebaõnnestumine konteksti järgi

[Kiire ebaõnnestumine](https://en.wikipedia.org/wiki/Fail-fast_system) (fail-fast) tähendab peatumist hetkel, mil midagi on valesti, keeldudes halva olekuga jätkamast, et probleem ilmneks valjult ja põhjuse lähedal. Turvaline ebaõnnestumine (fail-safe) tähendab degradeerumist teadaolevasse kahjutusse olekusse ja jätkata teenindamist, mida turvaliselt saab. Kumbki pole universaalselt õige ja oskus on valida konteksti järgi. Arenduse ajal ja sisemistel piiridel on kiire ebaõnnestumine sõber: rikutud invariandi peal peatuv programm annab lühikese virnajälje, mitte pika müsteeriumi. Tootmises, kasutajale suunatud süsteemi servades, võidab sageli turvaline ebaõnnestumine: tühja tulemust tagastav soovituspaneel on parem kui ostu vormistamise leht, mis ei laadu.

Otsustage see teadlikult iga piiri kohta ja pange otsus kirja. Lennujuhtimise või meditsiiniseadme komponent ebaõnnestub turvaliselt määratletud olekusse, sest rikutud andmetel jätkamine võib kedagi vigastada. Pearaamatu kanne ebaõnnestub kiiresti, sest vale kirje postitamine on hullem kui postitamata jätmine. Vale paarimine on ohtlik mõlemas suunas: turvaline ebaõnnestumine seal, kus oli vaja kiiret, peidab rikkumise, ja kiire ebaõnnestumine seal, kus oli vaja turvalist, muudab kosmeetilise häire katkestuseks.

### Valige veasignaali mehhanism ja kasutage seda järjepidevalt

Keeled annavad kaks laia viisi märku anda, et midagi läks valesti. [Erandite käsitlus](https://en.wikipedia.org/wiki/Exception_handling) viskab objekti kutsevirnas üles, kuni mingi käsitleja selle püüab, eraldades veatee põhiloogikast. Alternatiiv on selged veaväärtused: funktsioon tagastab nii tulemuse kui ka vea ja kutsuja peab mõlemat kontrollima. Paljud tänapäevased keeled vormistavad viimase [tulemustüübiga](https://en.wikipedia.org/wiki/Result_type) (sageli Result või Either), mis sunnib kutsujat enne väärtuse kasutamist lahti pakkima kas õnnestumise või ebaõnnestumise. Igal lähenemisel on hind. Erandid hoiavad õnneliku tee puhtana, kuid võivad peita juhtimisvoogu ja ahvatleda arendajaid kõike püüdvate plokkide poole, mis kustutavad infot. Selged tulemused teevad iga rikke tüübisignatuuris nähtavaks, kuid lisavad tseremooniat ja neid saab eirata, kui keel ei sunni kontrolli.

Õige vastus puudutab vähem seda, milline mehhanism, kui järjepidevust ja ausust. Valige idioom, mida teie keel ja ökosüsteem soosivad, ja rakendage seda teenustes ühtlaselt, et lugeja teaks alati, kuidas rike rändab. Reserveerige erandid tõeliselt erakordsetele olukordadele, mitte tavalisele juhtimisvoole nagu „kasutajat ei leitud“, mida on parem modelleerida tavalise tulemusena. Mida iganes valite, ärge kunagi laske rikkel muutuda nähtamatuks: kontrollimata veaväärtus on sama ohtlik kui tühi catch-plokk. Suures koodibaasis võidab kirjalik kokkulepe pluss eiratud vigu märgistav linter iga üksikisiku eelistust.

### Tehke veakäsitluse leping selgeks

Igal funktsioonil ja API-l on veakäsitluse leping, olgu see kirjas või mitte. See vastab: mis võib siin valesti minna, kuidas saate sellest teada ja mida on oleku kohta tagatud, kui see juhtub? Tehke see leping selgeks. Dokumenteerige, milliseid vigu funktsioon võib tagastada või visata, eristage taastatavad vead (kutsuja saab mõistlikult uuesti proovida või varuvarianti kasutada) taastamatutest (kutsuja ei saa seda parandada ja peaks edasi saatma või katkestama) ning märkige, kas funktsioon jätab rikke korral oleku muutmata. See viimane omadus, vahel nimetatud tugevaks erandigarantiiks, tähendab, et ebaõnnestunud kutse on, nagu seda poleks olnud, mis laseb kutsujal turvaliselt uuesti proovida.

Avaliku või meeskondadevahelise API puhul on see leping liidese osa, sama päris kui parameetrite tüübid. Kavandage väike stabiilne veataksonoomia: piiratud kategooriate kogum nagu valideerimisviga, ei leitud, konflikt, volitamata, sõltuvus kättesaamatu ja sisemine viga. Siis saavad kutsujad hargneda kategooria järgi stringe parsimata. Selge taksonoomia teeb veakäsitluse paljudes teenustes komponeeritavaks ja rikked auditeeritavaks, sest iga rike vastab teadaolevale nimelisele liigile.

### Valideerige piiridel ja kaitske ilma paranoiata

Käsitlege usalduspiiri ületavaid andmeid (võrgupäring, fail, kasutaja sisend, sõnum teisest teenusest) vaenulikena, kuni need on valideeritud, ning valideerige need piiril, üks kord, põhjalikult. See on [kaitsev programmeerimine](https://en.wikipedia.org/wiki/Defensive_programming), rakendatud otsustusvõimega. Mooduli sees, mille sisendid olete juba valideerinud, peidavad liiased kontrollid igal real loogikat ja suruvad maha just need rikked, mida tahaksite näha. Distsipliin on: kaitske kõvasti servades, usaldage nende sees. Valideerige struktuur, vahemikud ja invariandid seal, kus andmed sisenevad, teisendage need tüüpideks, mis teevad lubamatud olekud esitamatuks, ja laske sisemisel koodil eeldada, et töötab puhaste andmetega.

Paranoial on päris hind. Nullikontrollide ja kaitsvate harude alla mattunud koodi on raskem lugeda ning, mis veel hullem, see muudab sageli selge rikke vaikseks õlakehituseks, tagastades vaikeväärtuse seal, kus oleks pidanud häire andma. Vigu varjav kaitsvus pole turvalisus; see on edasilükkamine.

### Tehke korduskatsed turvaliseks, piiratuks ja viisakaks

Paljud rikked on mööduvad: hetkeline võrguhäire, taaskäivituv teenus, lühike lukukonkureerimine. Igas hajussüsteemis (peatükk 3.3) on need osalised tõrked pigem norm kui erand. Uuesti proovimine on loomulik vastus, kuid naiivne korduskatsete tsükkel on laetud relv. Esiteks tehke korratav operatsioon [idempotentseks](https://en.wikipedia.org/wiki/Idempotence), mis tähendab, et selle kaks korda tegemisel on sama mõju kui ühel korral. Ilma idempotentsuseta võib ajalõpu järel korduskatse võtta kaardilt raha kaks korda või luua kaks kirjet, sest te ei saa öelda, kas esimene katse ebaõnnestus või kadus ainult selle kinnitus. Kasutage kirjutamiste jaoks idempotentsuse võtmeid, et vastuvõtja tunneks kordust ära ja dubleerimise eemaldaks.

Teiseks seadke igale kaugkutsele ajalõpp, et rippuv sõltuvus ei saaks teid riputada. Kolmandaks hajutage korduskatsed [eksponentsiaalse taganemisega](https://en.wikipedia.org/wiki/Exponential_backoff), kahekordistades ootamist iga katse järel, ja lisage värinat (väike juhuslik viivitus), et tuhat korraga taastuvat klienti ei sünkroniseeruks rüseluseks, mis lööb taastuva teenuse tagasi maha. Neljandaks piirake korduskatsete arvu ja koguaega ning loobuge seejärel viisakalt. Piirideta, taganemiseta, värinata ja idempotentsuseta korduskatsed on üks levinumaid viise, kuidas väike häire muutub enda tekitatud katkestuseks.

### Lisage koodi kaitselülitid, vaheseinad ja sujuv halvenemine

Kui sõltuvus on tõesti maas, raiskab uuesti proovimine ainult vaeva ja süvendab auku. [Kaitselüliti](https://en.wikipedia.org/wiki/Circuit_breaker_design_pattern) (circuit breaker) jälgib sõltuvuse kutsete ebaõnnestumise määra ja, kui rikked ületavad läve, „avaneb“, et ebaõnnestuda jahtumisperioodil kohe, mitte oodata hukule määratud kutseid. Pärast jahtumist laseb see proovikutse läbi ja sulgub uuesti, kui sõltuvus on taastunud. See kaitseb nii teie kutsujaid (kiired ennustatavad rikked kuhjuvate ajalõppude asemel) kui ka vaevlevat sõltuvust (hingamisruum taastumiseks). Vaheseina muster (bulkhead), mis on nimetatud laeva veekindlate kambrite järgi, eraldab ressursid nii, et üks küllastunud sõltuvus ei saaks neelata iga lõime või ühendust ja uputada kogu protsessi; annate igale sõltuvusele oma piiratud kogumi.

Need mustrid paarituvad koodi tasandil sujuva halvenemisega: kui mitteoluline sõltuvus on kättesaamatu, tagastage vea asemel vähendatud, kuid kasulik tulemus. Näidake vahemälus olevaid andmeid vananemise märkega, peitke isikupärastamise paneel, pange kirjutamine hilisemaks järjekorda. See on peatüki 3.5 süsteemitaseme vastupidavuse kohalik täiendus: arhitektuur pakub masinatevahelist liiasust ja kood mõistlikku käitumist, kui mõni osa puudub.

### Mähkige vead kontekstiga ja ärge neid kunagi neelake

Kümme kihti kõrgemalt juhtumise kohast loetud viga „ühendus keeldutud“ on peaaegu kasutu. Kui viga levib, mähkige see kontekstiga: mida püüdsite teha, milline olem või päring, milline sõltuvus, säilitades algpõhjuse, et juur ei kaoks. Head keeled ja teegid toetavad seda veaaheldamist otse. Eesmärk on, et üks logirida ütleks valveinsenerile, mis ebaõnnestus, millise operatsiooni ajal ja millise sisendiga. See on peatüki 9.2 jälgitavuse ja peatüki 2.15 silumise toormaterjal.

Surmapatt on vea neelamine: tühi catch-plokk, eiratud tagastusväärtus, `catch`, mis logib silumistasemel ja jätkab, nagu midagi poleks juhtunud. Neelatud viga ei kao; see kerkib hiljem uuesti esile rikutud andmete või seletamatu defektina, nüüd põhjusest eraldatuna. Iga viga peab saama ühe kolmest saatusest: käsitlege see (taastuge või halvenege), mähkige ja saatke edasi või logige virna tipus täieliku kontekstiga ja ebaõnnestuge. Kui püüate vea ega tee ühtki neist, olete valinud tulevase intsidendi peitmise oma tulevase mina eest.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Erandid | Puhas õnnelik tee; raske eirata, kui kontrollimata | Varjatud juhtimisvoog; ahvatleb kõike püüdvale kustutamisele |
| Selged veaväärtused / tulemustüübid | Rike nähtav signatuuris; sunnib käsitlema | Rohkem tseremooniat; jõustamiseta saab eirata |
| Kiire ebaõnnestumine | Toob vead valjult esile, põhjuse lähedal | Kehv kasutajakogemus, kui kasutada servas |
| Turvaline ebaõnnestumine | Teenindab edasi; kaitseb kasutajaid ja andmeid | Võib varjata rikkumist, kui kasutada seal, kus oli vaja kiiret |
| Korduskatsed taganemisega | Sõidab mööduvatest riketest automaatselt üle | Võimendab koormust ja topeltkirjutab ilma idempotentsuseta |
| Kaitselüliti | Kiired rikked; laseb sõltuvustel taastuda | Lisatud olek ja häälestus; võib varjata püsivat probleemi |
| Kaitsev valideerimine piiridel | Tabab halvad andmed vara, korra, valjult | Üle tehtuna risustab loogikat ja peidab päris rikkeid |

Keskne pinge on nähtavuse ja müra vahel. Käsitlege vigu liiga vaikselt ja peidate probleemid, kuni need on kallid; liiga valjult ja kõikjal ning uputate signaali tseremooniasse ja varjate olulisi rikkeid. Lahendage see asukoha ja kavatsuse järgi. Olge valju ja range piiridel, kus sisenevad halvad andmed ja sõltuvuste rikked. Olge vaikne ja usaldav sisemuses, kus sisendid on juba puhtad. Otsustage kiire versus turvaline ebaõnnestumine iga piiri kohta ja pange kirja. Eesmärk on kood, kus igal rikkel on täpselt üks selge omanik ja üks selge saatus ning miski ei kuku vaikselt pragude vahele.

## Küsimused meeskonnaga arutamiseks

1. **Kas meil on teenuste lõikes üks ühine veataksonoomia ja veakäsitluse kokkulepe või improviseerib iga meeskond?** Suures meeskonnas on see erinevus rikete vahel, mis komponeeruvad, ja rikete vahel, mis segadusse ajavad. Kui üks teenus tagastab valideerimisprobleemi korral HTTP 500, teine viskab tüübitud erandi ja kolmas tagastab nulli, muutub iga lõimimine läbirääkimiseks ja iga intsident tõlkimisharjutuseks. Tooge näiteid samast loogilisest rikkest, näiteks „kirjet ei leitud“, nagu see ilmub kolmes teenuses, ja vaadake, kui erinevalt nad sellest märku annavad. Vastus peaks muutuma kirjalikuks standardiks: piiratud veakategooriate kogum, järjepidev märguandmise viis ja linter või ülevaatuse kontrollnimekiri, mis seda jõustab. Järjepidevus tasub siin end ära igas tulevases lõimimises, auditis ja valvevahetuses.

2. **Kas oleme iga kriitilise piiri jaoks teadlikult valinud kiire või turvalise ebaõnnestumise ja kas kood vastab valikule?** Enamik meeskondi pole seda otsust kunagi selgelt teinud, mis tähendab, et selle tegi nende eest see, kes koodi esimesena kirjutas, ja ebajärjekindlalt. Vastukaalud on päris: turvaline ebaõnnestumine hoiab kasutajad teenindatud, kuid võib lasta rikkumisel levida, kiire ebaõnnestumine kaitseb andmeid, kuid võib muuta väikese sõltuvuse katkestuse nähtavaks rikkeks. Tooge intsidentide ajalugu ja küsige halvimate paari kohta, kas kood ebaõnnestus nii, nagu oleksite eelnevalt küsimise korral valinud. Tahetav tõend on piiride kaart teadliku sildiga igaühel, eriti seal, kus on mängus raha, turvalisus või kodanike kirjed. Kus silt ja kood on eri meelt, olete leidnud järgmise paranduse.

3. **Millal viimati harjutasime veateed teadlikult ja kas see käitus kavandatult?** Veatee on tavaliselt vähimtestitud kood, mis teil on, ometi võidetakse või kaotatakse usaldus just seal, ja „me ebaõnnestume turvaliselt“ on väide, mida te ei saa toetada, kui pole kunagi näinud seda juhtumas. Idempotentsuseta korduskatsete tsükkel, vale lävega kaitselüliti, harva tabatavas harus neelatud erand: need peituvad, kuni päris intsident leiab need teie eest. Tooge tahtliku rikke süstimise (tapetud sõltuvus, esile kutsutud ajalõpp, vigane sisu) tulemused realistlikus keskkonnas. Järgnev tegevus on teha rikke süstimine rutiinseks, nii et taastumist, halvenemist ja turvalise ebaõnnestumise käitumist kontrollitakse pidevalt, mitte ei loodeta. Iga veatee, mida te pole kunagi käivitanud, on testimata lubadus.

4. **Millised meie kirjutamisoperatsioonid on idempotentsed ja kus korduskatse kaotatud kinnituse järel dubleeriks päriselu mõju, näiteks makse või kirje?** Uuesti proovimine on levinud vastupidavuse refleks ja hooletult tehtuna levinuim viis, kuidas mööduv häire muutub dubleeritud rahaks või andmeteks. Suures meeskonnas elab korduskatsete loogika sageli korraga ühistes klientides, vahevaras ja üksikteenustes, nii et ühe kirjutamise võib mitmes kihis uuesti proovida, ilma et keegi omaks kogukäitumist. Konkureeriv tõmme on, et idempotentsuse võtmed, dubleerimise eemaldamine ja salvestatud päringutulemused lisavad salvestusmahtu ja koodi ning tarne surve all meeskonnad jätavad need vahele kirjutamiste puhul, mida ekslikult turvaliseks peavad. Tooge väljapoole nähtavate kirjutamiste inventuur, igaüks märgitud selle järgi, kas tal on idempotentsuse võti ja kuidas vastuvõtja kordust ära tunneb ja dubleerimist eemaldab. Suurettevõtte ja riigiasutuse keskkonnas märgistage esimesena need, mis liigutavad raha või muudavad kodaniku kirjet, sest topeltmakse või dubleeritud toetus on auditileid ja vahel õiguslik risk, mitte lihtsalt defekt.

5. **Kas meie ajalõpud, kaitselülitid ja vaheseinad tulevad ühest ühisest testitud teegist või koob igaüks oma?** Neid mustreid on kerge kirjeldada ja kerge peenelt valesti teha: puuduv ajalõpp, lävi, mis kunagi ei rakendu, ühenduste kogum, mille suurus laseb ühel aeglasel sõltuvusel kogu protsessi nälga jätta. Kui iga meeskond teostab need uuesti, koguneb palju veidi katkisi koopiaid ja pole ühtki kohta, kus leitud puudus parandada. Konkureeriv kaalutlus on, et ühine teek sunnib ühise liidese ja uuendamisrütmi ning ebatavaliste käituskeskkondade või latentsusvajadustega meeskonnad võivad nuriseda või sellest mööda minna. Tooge ülevaade, mitu erinevat korduskatse- ja kaitselüliti teostust tootmises tegelikult töötab ja millistel teenustel puudub väljuvatel kutsetel ajalõpp üldse. Suurettevõttele või asutusele annab kontrollitud ühine teek turbeülevaatajatele ja audiitoritele ka ühe sertifitseeritava komponendi kümnete asemel, mis alandab iga ülevaatuse kulu.

6. **Kui eile öösel juhtus intsident, kas iga valveinsener suudaks selle ühe logirea põhjal jälitada ja kas audiitor näeks hiljem iga süsteemi salvestatud riket?** Mähitud, kategoriseeritud ja hästi logitud viga on erinevus kümneminutilise diagnoosi ja südaöise väljakaevamise vahel ning neelatud viga on tulevane intsident, mille olete enda eest peitnud. Suures meeskonnas ületavad rikked paljusid teenusehüppeid, seega tuleb väärtus järjepidevast kontekstist ja korrelatsiooniidentifikaatoritest, mis neid hüppeid üle elavad, mitte ühegi meeskonna hoolsusest. Konkureeriv pinge on kulu ja müra: logige kõik ja uputate signaali ning maksate selle hoidmise eest; logige liiga vähe ega saa juhtunut rekonstrueerida. Tooge päris hiljutine rike ja käige selle jälg otsast lõpuni läbi, märkides iga hüppe, kus kontekst kaotati või viga püüti ja ära visati. Reguleeritud ja riiklikes süsteemides käsitlege seda vastavusomadusena, sest auditeerimatu rike või otsus, mida aastaid hiljem seletada ei saa, on õiguslik risk, mitte lihtsalt käitamise lünk.

## Sektori vaade

**Idufirma.** Käputäie inseneride ja varurajata kulutage veakäsitluse eelarve sinna, kus rike maksab teile kliendi või andmed: seadke igale väljuvale kutsele ajalõpp, tehke raha liigutavad kirjutamised idempotentseks ja lisage lintimisreegel eiratud vigade vastu. Jätke keerukas raamistik vahele; tulemustüüp tuumfunktsioonidele ja sujuv halvenemine mittekriitilistel sõltuvustel ostavad enamiku turvalisusest mõne päeva tööga. Ebaõnnestuge arenduses kiiresti, et vead ilmneksid valjult, ja hoiduge kaitselülitit käsitsi kudumast enne, kui teil on tegelikult sõltuvus, mis seda väärib.

**Väikeettevõte.** Kui pole vastupidavusspetsialisti ja eelarve on kitsas, toetuge sellele, mida keel, raamistik ja pilveteenuse pakkuja juba annavad, mitte mustrite nullist ehitamisele: hallatud järjekorrad, pakkujapoolsed korduskatsed ja teegi ajalõpud katavad rohkem, kui enamik meeskondi ootab. Raamistage otsus ostmise versus ehitamisena ja ostke seal, kus küps sõltuvus käsitleb korduskatseid, taganemist ja idempotentsust teie eest. Keskendage napp tähelepanu ühele-kahele piirile, kus vale või kaotatud tehing tõesti kahjustaks, ja veenduge, et need ebaõnnestuvad turvaliselt ja jätavad jälje.

**Suurettevõte.** Paljude meeskondade lõikes on auhind järjepidevus: üks ühine veataksonoomia, ühine teek ajalõppudele, korduskatsetele, kaitselülititele ja vaheseintele ning linter ja ülevaatuse kontrollnimekiri, mis neid torustikus jõustavad. Toitke iga viga ühtsesse jälgitavusplatvormi korrelatsiooniidentifikaatoritega, et rike oleks teenusehüppeid mööda jälitatav, ja standardige piiri kaupa kiire versus turvalise ebaõnnestumise otsused, et auditid leiaksid dokumenteeritud kaitstava mustri, mitte kohalike harjumuste puistu. Juhtige ühist teeki päris tootena, sest seal üks kord parandatud puudus on parandatud kõikjal.

**Riigisektor.** Korrektsus, turvaline ebaõnnestumine ja vastupidav auditirada on kohustused, mitte eelistused. Ebaõnnestuge kiiresti iga rahasse või õigustatusse puutuva rikutud invariandi peal, valideerige iga kodanikule suunatud sisend piiril ja kirjutage iga rike muutumatusse logisse piisava kontekstiga, et otsust saaks aastaid hiljem seletada ja üle vaadata. Hanked ja pikad süsteemide eluead tähendavad, et veakäsitluse lepingud tuleb dokumenteerida, et ametnikud saaksid koodi hooldada kaua pärast algsete autorite lahkumist, ja iga tarnija komponent peab avaldama oma rikkekäitumise, mitte peitma selle läbipaistmatu liidese taha.

## Näited

**Idufirma.** Nelja inimesega idufirma tarnib rakenduse, mis kutsub kolmanda osapoole makseteenust ja e-posti teenust. Varakult lisatakse naiivne korduskatsete tsükkel ja võetakse kliendilt kohe raha kaks korda, kui ajalõpp varjab õnnestunud makset. Parandus õpetab õppetunni: igale kirjutamisele lisatakse idempotentsuse võtmed, igale väljuvale kutsele ajalõpp ja minnakse üle eksponentsiaalsele taganemisele värinaga. Tuumteenuse funktsioonidele võetakse tulemustüüp, et rike paistaks signatuuris, ja lintimisreegel märgistab iga eiratud vea. Kui e-kirja saatmine ebaõnnestub, halveneb ostu vormistamine sujuvalt, pannes sõnumi järjekorda, mitte blokeerides müüki. Distsipliin maksab paar päeva ja säästab neid intsidentide klassist, mis oleks maksnud tagasimaksetes ja usalduses palju rohkem.

**Suurettevõte.** Ülemaailmne logistikaettevõte käitab sadu teenuseid ja standardib veakäsitluse kõigi lõikes. Iga teenus kujutab rikked ühisesse taksonoomiasse (valideerimine, ei leitud, konflikt, sõltuvus kättesaamatu, sisemine), nii et kutsujad hargnevad kategooria, mitte sõnumite parsimise järgi. Ühine teek pakub kaitselüliteid, piiratud korduskatseid taganemise ja värinaga ning vaheseintega ühenduste kogumeid, nii et keegi ei koo neid mustreid valesti. Iga viga logitakse korrelatsioonikontekstiga, mis toidab peatüki 9.2 jälgitavusplatvormi, nii et valveinsener saab jälitada rikke teenusehüppeid mööda ühest reast. Kuna standard on ühtne ja torustikus jõustatud, liiguvad insenerid kindlalt võõraste teenuste vahel ja audiitorid näevad, et iga rike on salvestatud, kategoriseeritud ja jälitatav.

**Riigisektor.** Riiklik toetuste asutus ehitab õigustatuse ja maksete süsteemi, kus vale vastus võib keelata kellelegi üüriraha või avaliku rahakoti arvelt üle maksta. Korrektsus ja turvaline ebaõnnestumine pole läbiräägitavad, seega ebaõnnestub kood kiiresti iga rikutud finantsinvariandi peal: arvutus, mis ei ühti, keeldub postitamast, mitte ei postita vale arvu. Iga kodanikule suunatud sisend valideeritakse piiril ja lubamatud olekud tehakse domeenitüüpides esitamatuks. Iga rike kirjutatakse muutumatusse auditilogisse täieliku kontekstiga, täites seadusliku nõude, et otsused oleksid aastaid hiljem seletatavad ja ülevaadatavad. Kui mittekriitiline sõltuvus, nagu dokumendi eelvaade, on maas, halveneb süsteem sujuvalt, nii et menetleja saab nõude ikka töödelda. Uued ametnikud pärivad koodi, mille veakäsitluse lepingud on dokumenteeritud, nii et nad saavad seda turvaliselt hooldada kaua pärast algsete autorite edasiliikumist.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Distsiplineeritud veakäsitluse tasuvus ilmneb vähemate, lühemate ja odavamate intsidentidena. Enamik tootmiskatkestusi pole eksootilised; need jälituvad neelatud erandile, puuduvale ajalõpule, korduskatsete tormile või piirile, mis usaldas andmeid, mida oleks pidanud valideerima. Igaüks on siin kirjeldatud mustritega ennetatav ja iga ennetatud intsident säästab mitte ainult katkestuse otsest kulu, vaid ka liituvaid hädareageerimise, kliendi lahkumise ja uurimise kulusid. Kuna mähitud hästi logitud viga saab diagnoosida tundide asemel minutitega, langeb keskmine taastumisaeg ja muudatuste ebaõnnestumise määr koos sellega, kui insenerid lakkavad veateed kartmast.

Kasutusele võtmise kulu on tagasihoidlik ja valdavalt ühekordne. Kirjutate veataksonoomia, pakute ühist teeki korduskatsetele ja kaitselülititele, et meeskonnad neid halvasti uuesti ei leiutaks, lisate lintimisreeglid eiratud vigade vastu ja harjutate rikke süstimist. Hooletuse kulu liitub vaikselt: neelatud vead kuhjuvad rikutud andmeteks, mida on kallis lahti harutada, ja ebajärjekindel käsitlus korrutab iga lõimimise ja iga auditi kulu. Reguleeritud ja riiklikes keskkondades on auditeerimatu rike vastavus- ja õigusrisk, mitte ainult inseneeriaprobleem. Juhtkonnale põhjendamiseks siduge veakäsitluse distsipliin mõõdikutega, mida nad juba jälgivad: intsidentide sagedus, keskmine taastumisaeg, muudatuste ebaõnnestumise määr ja auditileiud.

## Antimustrid ja lõksud

- **Vaikne neelamine:** tühjad catch-plokid ja eiratud tagastusväärtused, mis muudavad rikke hilinenud eraldatud müsteeriumiks.
- **Kõike püüdev kustutamine:** lai `catch`, mis logib üldise sõnumi ja viskab ära algse vea ja selle konteksti.
- **Korduskatsed ilma idempotentsuseta:** mitteidempotentsete kirjutamiste uuesti käivitamine ajalõpu järel, mis võtab raha kaks korda või dubleerib kirjeid.
- **Korduskatsete tormid:** taganemist, värinat ega piiri pole, nii et kliendid sünkroniseeruvad ja löövad taastuva sõltuvuse tagasi maha.
- **Ajalõppude puudumine:** piiramata kaugkutsed, mis lasevad ühel rippuval sõltuvusel lõimed ammendada ja kogu protsessi külmutada.
- **Erandid juhtimisvoona:** viskamine ja püüdmine tavaliste tulemuste, nagu „ei leitud“, jaoks, mis peidab loogikat ja aeglustab koodi.
- **Kaitseparanoia:** kontrollid igal real, mis matavad loogika ja muudavad päris rikked vaikseteks vaikeväärtusteks.
- **Stringidena tüübitud vead:** kutsujad parsivad veateate teksti, sest pole stabiilset kategoriseeritud taksonoomiat, mille järgi hargneda.
- **Turvaline ebaõnnestumine seal, kus oli vaja kiiret:** rikutud olekuga jätkamine süsteemis, kus vale vastus on hullem kui puuduv.

## Küpsusmudel

- **Tase 1, algatamine:** veakäsitlus on juhuslik ja reaktiivne, arendaja kaupa otsustatud. Tühjad catch-plokid ja eiratud tagastused on tavalised, korduskatsed naiivsed, ajalõpud puuduvad ja rikked ilmnevad rikutud andmete või salapäraste defektidena ilma järjepideva logimiseta.
- **Tase 2, arendamine:** meeskonnad võtavad põhitavad, kuid ebajärjekindlalt. Vigu logitakse mõningase kontekstiga, ilmset neelamist ei soosita ülevaatusel ning ajalõpud ja lihtsad korduskatsed on olemas, kuid kokkulepped erinevad teenustes, idempotentsus on laiguline ja veateed testitakse harva.
- **Tase 3, standardimine:** ühine veataksonoomia ja käsitluse kokkulepe on dokumenteeritud ja jõustatud kogu organisatsioonis. Piirivalideerimine, idempotentsed korduskatsed taganemise ja värinaga, kaitselülitid, vaheseinad ja vigade mähkimine on standard, mida pakuvad ühised teegid, ning iga viga toidab ühtset jälgitavustorustikku.
- **Tase 4, juhtimine:** veakäsitluse käitumist mõõdetakse lähtetasemete suhtes ja juhitakse andmetega. Teenuste lõikes jälgitakse korduskatsete määra, kaitselüliti rakendumisi, ajalõppude arvu, staatilise analüüsi neelatud vigade leide, keskmist taastumisaega ja muudatuste ebaõnnestumise määra; kaitselülitite lävesid ja ajalõppe häälestatakse täheldatud latentsuse ja rikke andmetest, mitte oletustest; rikke süstimine käib ajakava järgi ning meeskonnad vaatavad need mõõdikud üle taandarengute tabamiseks ja iga kiire või turvalise ebaõnnestumise valiku tõendites hoidmiseks.
- **Tase 5, orkestreerimine:** vastupidavus on lõimitud tarne ja riskiplaneerimisega ning seda täiustatakse pidevalt. Taksonoomia, ühised teegid ja standardid arenevad iga intsidendi põhjal, kaose- ja rikke süstimise katsed on rutiinsed ning organisatsioon kohandab ajalõppe, lülitite lävesid, halvenemisstrateegiaid ja piiriotsuseid, kui liiklus, sõltuvused ja riskipilt nihkuvad.

## Arutelumõtted

1. Kus teie koodibaasis praegu viga neelatakse ja kuidas teaksite, kui eksite, arvates, et ei neelata?
2. Millised teie kirjutamisoperatsioonid on idempotentsed ja millised täidetaks kaks korda, kui korduskatse käivituks kaotatud kinnituse järel?
3. Kas „kasutajat ei leitud“ peaks olema erand, veaväärtus või tavaline tulemus ja kas meeskond vastab sellele järjepidevalt?
4. Mis on tegelik reegel selle kohta, kus valideerimine toimub, ja kas suudate näidata piiri, mis usaldab andmeid, mida ei tohiks?
5. Kuidas otsustate kaitselüliti läve ja jahtumisaja ning kuidas teaksite, et praegused seaded on valed?
6. Kui audiitor paluks näha iga riket, mida süsteem eelmisel kuul koges, kas suudaksite selle esitada kategoriseeritult ja kontekstiga?

## Põhijäreldused

- Eristage rikkeid, vigu ja tõrkeid ning katkestage ahel enne, kui sisemine viga muutub nähtavaks tõrkeks.
- Valige kiire või turvaline ebaõnnestumine piiri kaupa teadlikult ja tehke iga funktsiooni veakäsitluse leping selgeks.
- Valideerige usalduspiiridel kõvasti ja usaldage nende sees; rikkeid varjav kaitsvus on edasilükkamine, mitte turvalisus.
- Tehke korduskatsed turvaliseks idempotentsuse, ajalõppude, eksponentsiaalse taganemise ja värinaga ning lisage koodi kaitselülitid ja sujuv halvenemine.
- Mähkige vead kontekstiga, toitke need jälgitavusse ja ärge neid kunagi neelake; iga viga tuleb käsitleda, edasi saata või logida ja esile tuua.

## Viited ja lisalugemine

- Michael T. Nygard, *Release It! Design and Deploy Production-Ready Software*
- Andrew Hunt ja David Thomas, *The Pragmatic Programmer*
- Steve McConnell, *Code Complete: A Practical Handbook of Software Construction*
- Betsy Beyer, Chris Jones, Jennifer Petoff ja Niall Richard Murphy (toim), *Site Reliability Engineering: How Google Runs Production Systems*
- Marc Brooker, „Timeouts, Retries, and Backoff with Jitter“, Amazon Builders' Library
- Martin Fowler, „CircuitBreaker“, martinfowler.com
- Nassim Nicholas Taleb, *Antifragile: Things That Gain from Disorder*
