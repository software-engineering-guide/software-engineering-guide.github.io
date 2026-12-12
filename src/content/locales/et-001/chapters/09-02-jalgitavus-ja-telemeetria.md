# 9.2 Jälgitavus ja telemeetria

## Ülevaade ja motivatsioon

[Telemeetria](https://en.wikipedia.org/wiki/Telemetry) on andmed, mida süsteem oma käitumise kohta väljastab: mõõdikud, logid, jäljed ja sündmused, mida töötavast tarkvarast kogutakse. Seire vastab küsimustele, mida teadsite juba esitada, sellest telemeetriast. Kas ketas on täis? Kas veamäär on üle läve? Kas teenus töötab? [Jälgitavus](https://en.wikipedia.org/wiki/Observability_(software)) on laiem. See on võime esitada uusi küsimusi süsteemi sisemise oleku kohta väljastpoolt, uut koodi tarnimata, nii et saate mõista käitumist, mida iial ette ei näinud. Kui süsteemid kasvavad hajutatud, [mikroteenuste](https://en.wikipedia.org/wiki/Microservices) ja [sündmuspõhisteks arhitektuurideks](https://en.wikipedia.org/wiki/Event-driven_architecture), on rikked, mis kõige rohkem haiget teevad, need, mida keegi ei oodanud, ja jälgitavus on see, mis laseb teil neid siluda. Seire ütleb teile, et midagi on valesti. Jälgitavus aitab teil välja selgitada, miks.

Suurte meeskondade jaoks on see vahe otsustav. Monoliiti võisite mõista, lugedes logisid ühes masinas. Kaasaegne platvorm hõlmab sadu teenuseid, paljusid meeskondi, mitut piirkonda ja kolmanda osapoole sõltuvusi, kus üks kasutajapäring võib puudutada kümneid komponente. Ükski inimene ei hoia kogu süsteemi oma peas. Jagatud, kvaliteetne telemeetria muutub sidekoeks, mis laseb igal inseneril päringut üle piiride jälgida, sümptomeid teenuste vahel joondada ja arutleda süsteemi üle, mida keegi täielikult ei oma. Ilma selleta venivad intsidendid pikaks, süüdistused lendavad meeskondade vahel ja algpõhjused jäävad peidetuks.

Ettevõtte ja valitsuse süsteemid tõstavad panuseid vastavuse, auditeeritavuse ja avaliku vastutusega. Reguleerijad võivad nõuda tõendeid selle kohta, kes mida ja millal kätte sai. Turbemeeskonnad vajavad telemeetriat sissetungide tuvastamiseks. Kodanikele suunatud teenused peavad näitama, et nad täidavad oma avaldatud jõudluskohustusi. Hea jälgitavus teenib neid kõiki korraga: see on inseneeriavahend, turbekontroll ja vastutusmehhanism ühes. Avatud instrumenteerimisele standardiseerimine väldib lukustust ühe tarnija patenteeritud agentidesse, mis loeb tohutult, kui süsteemid peavad kestma aastakümneid ja üle elama hanketsükleid.

*Vt ka:* peatükk 9.1 (töökindlusinseneeria ja SLO-d), peatükk 9.3 (intsidendihaldus) ja peatükk 3.3 (hajussüsteemid).

## Põhiprintsiibid

- **Instrumenteerige tundmatute küsimuste jaoks.** Kavandage telemeetria nii, et saate uurida uudseid rikkeid, lisaks neile, mida ette nägite.
- **Kolm sammast, üks lugu.** Mõõdikud, logid ja jäljed on täiendavad vaated; nende väärtus korrutub, kui need on korreleeritud, mitte siloseeritud.
- **Struktureerige kõik.** Struktureeritud, masinaga parsitav telemeetria järjepidevate väljadega võidab vabateksti, mida saavad lugeda ainult inimesed.
- **Korreleerige jagatud identifikaatoritega.** Kõikjale levitatud jäljendi- ja päringu-ID-d laseb teil ühe sündmuse teenuste vahel kokku õmmelda.
- **Häirige sümptomite, mitte põhjuste pealt.** Kutsuge inimesi välja kasutajale nähtavate probleemide korral; laske armatuurlaudadel ja uurimisel aluspõhjus esile tuua.
- **Iga kutse peab olema tegutsemist võimaldav.** Häire, mis ei nõua inimtegevust, on müra, mis erodeerib usaldust ja põhjustab väsimust.
- **Kõrge kardinaalsus on funktsioon.** Võime viilutada kasutaja, päringu, piirkonna ja versiooni järgi on see, mis teeb tootmises silumise võimalikuks.
- **Omage oma instrumenteerimist.** Standardiseerige avatud, tarnijaneutraalsele telemeetriale, et kontrollida oma andmeid ja saaksite taustasüsteemi vahetada.

## Soovitused

### Ehitage kolmele sambale ja kaugemale

**Mõõdikud** on numbrilised aegread, odavad salvestada ja ideaalsed armatuurlaudade, trendide ja häirelävede jaoks. **Logid** on sündmuste diskreetsed, ajatembeldatud kirjed, detailirikkad ja hädavajalikud kohtuekspertiisi uurimiseks. **[Jäljed](https://en.wikipedia.org/wiki/Tracing_(software))** järgivad ühte päringut, kui see liigub teenuste vahel, näidates latentsust ja sõltuvusi üle hajutatud väljakutsegraafi. Nendest kaugemale kaaluge **sündmusi** (tähendusrikkad olekumuutused, nagu juurutused), **profiile** (kus kood kulutab CPU-d ja mälu) ja tegeliku kliendikogemuse [päris kasutajate seiret](https://en.wikipedia.org/wiki/Real_user_monitoring). Ükski sammas ei ole üksi piisav. Eesmärk on liikuda uurimise ajal nende vahel sujuvalt.

### Standardiseerige OpenTelemetryle ja struktureeritud logimisele

Võtke [OpenTelemetry](https://en.wikipedia.org/wiki/OpenTelemetry) kasutusele tarnijaneutraalse standardina mõõdikute, logide ja jälgede genereerimiseks ja kogumiseks. See eraldab instrumenteerimise analüüsi taustasüsteemist, nii et saate tarnijaid vahetada ilma sadu teenuseid uuesti instrumenteerimata. See omadus on kriitiline pikaealiste ettevõtte ja valitsuse süsteemide jaoks. Väljastage logid struktureeritud kirjetena (näiteks JSON) järjepidevate väljanimedega ajatempli, tõsiduse, teenuse ja identifikaatorite jaoks. Levitage jäljendi- või korrelatsiooni-ID serva kaudu läbi iga allavoolu väljakutse ja lisage see igale logireale ja mõõdiku näidisele, nii et kolm sammast seostuvad automaatselt.

### Kavandage häired tegutsemist võimaldavaks ja vähese müraga

Teie häirefilosoofia otsustab, kas valve on jätkusuutlik. Häirige peamiselt sümptomite pealt, mida kasutajad tunnevad, väljendatuna SLO ([teenusetaseme eesmärgi](https://en.wikipedia.org/wiki/Service-level_objective)) põlemiskiirustena. Kutsuge välja, kui põletate oma veaeelarvet (lubatud puudujääk sellest eesmärgist) piisavalt kiiresti selle rikkumiseks, kasutades mitme-akna põlemiskiiruse häireid kiire tuvastamise ja valehäirete tasakaalustamiseks. Reserveerige kutsumine probleemidele, mis vajavad kohest inimtegevust, ja suunake kõik muu piletitesse või armatuurlaudadele. Kärpige halastamatult häired, mis käivituvad ilma tegevust nõudmata, sest häirevälsus on peamine tegelike intsidentide märkamata jäämise ja valve läbipõlemise põhjus. Iga häire peaks viitama käsiraamatule.

### Modelleerige tervist armatuurlaudade ja SLO seirega

Ehitage armatuurlauad selge terviklikkuse mudeli ümber, mitte iga teie omatava mõõdiku seina. Hea lähtekoht on „neli kuldset signaali“: latentsus, liiklus, vead ja küllastus. Looge teenusetaseme armatuurlauad, mis näitavad SLO seisundit ja allesjäänud veaeelarvet ühe pilguga, pluss kõrgema taseme armatuurlauad, mis modelleerivad süsteemi ja kasutajateekonna üldist tervist. Kureerige neid tahtlikult, sest armatuurlauad, mis näitavad kõike, ei edasta midagi. Hoidke need häirete ja käsiraamatute lähedal, nii et reageerijad liiguksid kiiresti signaalilt kontekstile ja tegevusele.

### Võimaldage tootmises silumine kõrge kardinaalsusega

Raskeimad tootmisprobleemid tabavad kitsast viilu: üks klient, üks piirkond, üks API versioon, üks seadmetüüp. Nende uurimiseks vajate **kõrge kardinaalsusega** telemeetriat, võimet rühmitada ja filtreerida paljude erinevate väärtustega väljade järgi, nagu kasutaja-ID või päringu-ID. Laiad, rikkalikult atribuudistatud sündmused, mis kannavad kirje kohta palju dimensioone, lasevad teil esitada tagantjärele suvalisi küsimusi. Hoidke piisavalt kardinaalsust ja valimi täpsust kõrvalekallete isoleerimiseks ning eelistage näidisega seotud jälgi, nii et mõõdiku tõus viib teid otse esindavate aeglaste päringuteni.

### Hallake kulu, säilitamist ja valimit

Telemeetria maht kasvab süsteemiga ja võib muutuda suureks kuluks. Seadke säilituspoliitikad andmeklasside kaupa: hoidke kõrge eraldusvõimega andmeid lühidalt ja agregaate kauem. Rakendage jälgedele nutikat valimit, kallutatud vigu ja aeglaseid päringuid säilitama, nii et hoiate huvitava saba, ilma et maksaksite iga rutiinse õnnestumise eest. Vaadake telemeetriakulutust regulaarselt üle, sest haldamata jälgitavuse kulud võivad konkureerida taristuga, mida nad jälgivad.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| Kõrge kardinaalsusega sündmused | Võimas silumine, küsige mida iganes | Kõrgem salvestus- ja päringukulu |
| Agressiivne valim | Madalam kulu, vähem müra | Võib jätta märkamata harvaesinevad sündmused |
| Sümptomipõhine häirimine | Vähem, tegutsemist võimaldavaid kutseid | Vajab häid SLO-sid hästi töötamiseks |
| OpenTelemetry standard | Tarnijaneutraalne, teisaldatav | Migratsioonivaev, küpsev tööriistastik |
| Pikk logide säilitamine | Parem kohtuekspertiis ja audit | Salvestuskulu, privaatsuse ekspositsioon |

Jälgitavuse otsused taanduvad pingele täpsuse ja kulu vahel. Kõige kogumine täieliku eraldusvõimega annab teile täiusliku tagantjärelenägemise, kuid mastaabis on see keelavalt kallis. Lõigake agressiivselt ja säästate raha, kuid võite ära visata ühe kirje, mis oleks katkestust selgitanud. Valim ja säilitustasemed on viis, kuidas küpsed meeskonnad seda joont käivad, hoides vigu ja kõrvalekaldeid, samal ajal kui rutiinsed andmed hõrenevad. Häirimise kompromiss on tundlikkuse ja müra vahel: liiga palju häireid põhjustab väsimust ja märkamata jäänud intsidente, liiga vähe laseb probleemidel mädaneda. Sümptomipõhine, SLO-põhine häirimine lahendab suure osa sellest, kuid ainult siis, kui teil on tähendusrikkad SLO-d paigas.

## Küsimused meeskonnaga arutamiseks

1. **Milline on teie plaan viia pärandteenused OpenTelemetryle ja kuidas vältida üleminekul kahe instrumenteerimiskuhja eest maksmist?** Tarnijaneutraalne instrumenteerimine on omadus, mis laseb teil taustasüsteemi vahetada ilma sadu teenuseid uuesti instrumenteerimata, ja see loeb kõige rohkem pikaealiste ettevõtte ja valitsuse süsteemide jaoks, mis ületavad ükskõik millise üksiku tarnijalepingu. Migratsioon on koht, kus head kavatsused takerduvad: pooleldi instrumenteeritud maastikud jätavad lüngad täpselt sinna, kus päring läheb uuelt teenuselt vanale, katkestades otsast lõpuni jälje. Tooge arutelule inventuur: millised teenused väljastavad patenteeritud agendi andmeid, millised OpenTelemetryt ja kus jälje kontekst piiril kaob. Otsustage järjestus, mis järgib päris päringuteid, mitte organisatsioonikaarte, ja eelarvestage akent, mil käitate mõlemat kogujat. Vastus määrab, kas te tegelikult omate oma telemeetriat või jääte ühe tarnija agentide külge lukustatuks.

2. **Millal viimati auditeerisite iga häire tegutsemisvõimekust ja kui paljud kutsed eelmisel kuul ei nõudnud inimtegevust?** Häirevälsus on peamine tegelike intsidentide märkamata jäämise ja valve läbipõlemise põhjus, seega kutse, mis tegevust ei vaja, ei ole kahjutu müra, see erodeerib aktiivselt reageerimist, millest sõltute. Tooge tõendid: tõmmake eelmise kuu kutsed, märkige iga tegutsetuks või ignoreerituks ja lugege, kui paljud viitasid käsiraamatule. Paljusid teenuseid hõlmava suure meeskonna jaoks desensibiliseerivad ühe meeskonna mürarikkad häired jagatud valve kõigi jaoks. Seadke standard, et iga kutse viitab käsiraamatule ja seostub SLO põlemiskiirusega, seejärel kustutage ülejäänud halastamatult. Selle auditi tulemus peaks otse vähendama teie kutsete mahtu ja ütlema, millistel teenustel pole nende häirete taga tähendusrikast SLO-d.

3. **Milline on teie jälgede valimistrateegia ja kui kindel te olete, et see hoiab vead ja aeglase saba?** Telemeetria maht kasvab süsteemiga ja haldamata jälgitavuse kulu võib konkureerida taristuga, mida see jälgib, seega te valimite, ja küsimus on, kas valimite nutikalt. Kardinaalsuse eemaldamine või valimine pimesi eemaldab täpselt need kirjed, mida on vaja kitsaste probleemide silumiseks, mis tabavad ühte klienti, ühte piirkonda või ühte API versiooni. Tooge oma praegused säilitustasemed ja valimireeglid: kas kaldute vigu ja aeglaseid päringuid säilitama, kasutades näidisega seotud jälgi, nii et mõõdiku tõus viib esindava aeglase päringuni? Auditeeritud ja privaatsusega seotud süsteemide jaoks leppige säilitamine kokku andmeminimeerimise reeglitega, et te ei kogu silumiseks isikuandmeid. Vastus seab paika, kuhu kulutate telemeetriaeelarvet ja kas teie järgmine raske katkestus on seletatav või mõistatus.

4. **Millised teie SLO-dest on päris kasutajateekonna kohustused ja millised on asendusmõõdikud, mida keegi väljaspool omavat meeskonda ei usu?** Sümptomipõhine häirimine töötab ainult siis, kui sümptomid vastavad asjadele, mida kasutajad tegelikult tunnevad, nii et häire, mis on ühendatud CPU lävega või väljamõeldud käideldavussihiga, kutsub inimesi välja probleemide pärast, mis ei pruugi loomulikult loeda, jäädes samal ajal vaikseks neis, mis loevad. Suure organisatsiooni jaoks on SLO-d ka leping, mis laseb sõltumatutel meeskondadel jagada valverotatsiooni, ilma et peaks iga intsidendi ajal tõsiduse üle uuesti vaidlema. Tooge praegune SLO kataloog, kasutajateekond, mida iga eesmärk kaitsma peab, ja viimase kvartali rikkumised sellega, kas kliendid tegelikult kaebasid. Ettevõtte ja valitsuse seadetes siduge kõige nähtavamad SLO-d avaldatud jõudluskohustustega, mida teenusele esitatakse, nii et sama põlemiskiiruse signaal, mis inseneri välja kutsub, on ka tõend, mida näitate reguleerijale või järelevalveasutusele. Arutelu peaks pensionistama asendusmõõdikud ja jätma teile lühikese eesmärkide nimekirja, mida mitteinsener tunneks ära kui lubadusi kasutajatele.

5. **Kes omab telemeetriaandmete valitsemist ja kas saate tõestada, et isikuandmed redigeeritakse enne, kui need teie jälgitavuse taustasüsteemi jõuavad?** Kõrge kardinaalsusega sündmused ja pikk logide säilitamine on just need omadused, mis teevad silumise võimalikuks, ja just need, mis muudavad jälgitavuse hoidla teie kasutajate isikuandmete haldamata koopiaks. Konkureeriv tõmme on päris: insenerid soovivad rikkalikumaid atribuute ja pikemat säilitamist, samal ajal kui privaatsus ja õigus soovivad andmeminimeerimist ja lühikesi eluiga. Tooge andmevoo kaart, mis näitab, millised väljad kannavad isiku- või tundlikke andmeid, kus redigeerimine või tokeniseerimine torustikus toimub ja millised on teie säilitustasemed andmeklassi kohta. Reguleeritud ja avalike süsteemide jaoks nimetage vastutav omanik, siduge säilitamine õigusliku alusega ja andmeminimeerimise reeglitega, mille all tegutsete, ning olge valmis näitama audiitorile, et juurdepääs telemeetriale endale on logitud ja kontrollitud. Vastus otsustab, kas teie jälgitavusplatvorm on vara või püsiv rikkumine, mis ootab avastamist.

6. **Kui intsident ületab mitme meeskonna teenused, kas teie telemeetria laseb ühel reageerijal päringut otsast lõpuni jälgida või katkeb jälg igal omandipiiril?** Korreleeritud, ID-ga levitatud telemeetria kogu lubadus on, et üks insener saab arutleda süsteemi üle, mida keegi täielikult ei oma, ja see lubadus variseb kokku täpselt seal piiril, kus jälje kontekst kaob või kus kaks meeskonda kasutavad ühildumatuid identifikaatoreid ja tööriistu. Kaaluge tõmmet meeskonna autonoomia poole jälgitavustööriistade valimisel versus killustatud maastiku jagatud kulu, kus iga üleandmine on katkestuse ajal ummiktee. Tooge hiljutise meeskondadevahelise intsidendi ajajoon ja märkige, kus reageerija lõnga kaotas, pluss inventuur, millised teenused levitavad ühist korrelatsiooni-ID-d ja millised mitte. Paljudest tarnijatest ja pikaealistest süsteemidest kokku pandud suure ettevõtte või valitsusplatvormi jaoks otsustage, kui palju tsentraalselt kohustate, jagatud jälje konteksti standardi ja ühise ID-skeemi, versus mida jätate meeskondadele, sest komponendid, mida aastakümnete jooksul uuesti hangite, peavad ikka samal päringul koos töötama. Vastus ütleb, kas teie järgmine meeskondadevaheline intsident on koordineeritud uurimine või näpuga näitamise voor.

## Sektori vaade

**Idufirma.** Käputäie teenuste ja ilma varukätteta instrumenteerige OpenTelemetryga esimesest päevast ja tarnige struktureeritud JSON-logisid, mis kannavad üht päringu-ID-d otsast lõpuni. See väike investeering muudab „rakendus on aeglane“ jäljeks, mida saate lugeda, ja hoiab teid vabana liikumast tasuta tasemelt tasulisele taustasüsteemile hiljem ilma uuesti instrumenteerimata. Jätke vahele keerukad armatuurlauad ja SLO masinavärk, kuni teil on kasutajaid, kelle kogemust saate tegelikult mõõta.

**Väikeettevõte.** Teil pole jälgitavusspetsialisti ja kitsas eelarve, seega toetuge hallatud taustasüsteemile, kus instrumenteerimine, salvestus ja armatuurlauad on pakendatud, mitte koostage oma kuhja. Ostmise-versus-ehitamise otsus soosib siin ostmist peaaegu alati; teie napp tähelepanu on paremini kulutatud kahele-kolmele kuldse signaali häirele, mis ütlevad, et teenus on maas, kui telemeetriatorustiku käitamisele. Seadke range säilitamispiirang, et telemeetriakulu ei saaks vaikselt ületada taristut, mida see jälgib.

**Suurettevõte.** Töö on valitsemine paljude meeskondade üle: jagatud OpenTelemetry standard, ühine korrelatsiooni-ID skeem ja kureeritud SLO armatuurlauad, nii et üks reageerija saab päringut jälgida kümnete teenuste üle. Hallake telemeetriat kulukeskusena säilitustasemete ja valimipoliitikaga, standardiseerige häirimine SLO põlemiskiirustele jagatud valve jätkusuutlikuks hoidmiseks ja kärpige mürarikkaid häireid tsentraalselt, nii et ühe meeskonna väsimus ei desensibiliseeri kõiki. Käsitlege instrumenteerimiskihti tarnijaneutraalse taristuna, mis ületab ükskõik millise üksiku taustasüsteemi lepingu.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad kavandit. Standardiseerige avatud instrumenteerimisele, nii et süsteem, mis peab töötama aastakümneid, elab üle uuesti hankimise erinevate tarnijate poolt, ilma et oleks pantvangis patenteeritud agentide käes, ja nõudke seda teisaldatavust lepingus. Kasutage struktureeritud auditilogisid, et näidata, kes millise kirjega ja millal kokku puutus, redigeerige või tokeniseerige isikuandmed enne telemeetriahoidlasse jõudmist ning leppige säilitamine kokku andmeminimeerimise õigusega. Avaldage SLO armatuurlauad kodanikele suunatud teenuste jaoks, nii et samad signaalid, mida teie insenerid jälgivad, on nähtav tõend kohustuste kohta, mille täitmist teilt nõutakse.

## Näited

**Idufirma.** Nelja inimesega idufirma tarnib mobiilse taustasüsteemi ja saab pidevalt ebamääraseid „rakendus on aeglane“ kaebusi, mida ta reprodutseerida ei suuda. Meeskond lisab oma käputäiele teenustele OpenTelemetry ja lülitub struktureeritud JSON-logidele päringu-ID-ga, mida kantakse rakendusest läbi iga hüppe. Järgmine aeglane teade laheneb minutitega: üks jälg näitab puuduvat andmebaasiindeksit tellimuste tabelis konkreetse päringu all. Kuna nad valisid avatud instrumenteerimise vara, liiguvad nad hiljem tasuta tasemelt tasulisele taustasüsteemile ilma midagi uuesti instrumenteerimata.

**Suurettevõte.** Suur e-kaubanduse platvorm instrumenteerib iga teenuse OpenTelemetryga, levitades jäljendi-ID kliendi brauserist läbi kassa, makse, laoseisu ja saatmise. Kui konversioon langeb, alustab valveinsener SLO põlemiskiiruse häirest, avab kassa armatuurlaua kuldsed signaalid, märkab kõrgendatud latentsust ühes piirkonnas ja järgib näidisjälge aeglase andmebaasikõneni ühes teenuses. Kõrge kardinaalsusega atribuudid näitavad, et probleem piirdub ühe tootekategooriaga, mis juhib sihipärase parenduse minutitega, mitte tundidega.

**Riigisektor.** Riiklik tervishoiuteenistus käitab patsiendikirjete platvormi range auditi ja privaatsusreeglite all. Struktureeritud logid jäädvustavad, kes millise kirjega ja millal kokku puutus, toites nii turbeseiret kui vastavusaruandlust, samal ajal kui isikut tuvastavad väljad redigeeritakse või tokeniseeritakse telemeetrias. Avalikud SLO armatuurlauad näitavad kodanikele suunatud kohtumiste broneerimise käideldavust ja latentsust. Avatud instrumenteerimisele standardiseerides väldib amet patenteeritud lukustust süsteemis, mis peab töötama aastakümneid ja mida erinevad tarnijad selle eluea jooksul uuesti hankivad.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Jälgitavuse peamine tulu on dramaatiline langus ajas, mis kulub intsidentide tuvastamiseks ja lahendamiseks. Teenuse jaoks, kus seisak on kallis, tasub keskmise lahendusaja lõikamine tundidelt minutitele tööriistastiku mitu korda ära ühe suure intsidendi jooksul. Jälgitavus säästab ka inseneeriaaega, mida muidu kulutaksite aimamisele, vigade reprodutseerimisele ja vaidlemisele selle üle, milline meeskond on süüdi, ning see lühendab tagasisideahelat, mis laseb meeskondadel kindlalt tarnida. Turbe- ja vastavusväärtus on samuti päris: sama telemeetria toetab sissetungide tuvastamist ja auditi tõendeid.

Omamise kogukulu hõlmab instrumenteerimisvaeva, telemeetria salvestus- ja päringukulusid ning distsipliini signaali müra seast kureerida. Need kulud on nähtavad ja korduvad, mis kiusab juhtkonda alainvesteerima. Mitte-omaksvõtmise kulu on suurem, kuid raskem näha: pikaajalised katkestused, diagnoosimata jõudlusprobleemid, turbeintsidendid, mis leitakse hilja või iial, ja insenerid, kes põlevad läbi häiretest, mille vastu nad midagi teha ei saa. Esitage juhtum konkreetsete intsidendiandmetega. Näidake hiljutiste katkestuste lahendusaega ja ärimõju ning projitseerige vähenemine, mida parem telemeetria tooks. Jälgitavuse raamistamine kindlustusena, mis ka tarnet kiirendab, mitte puhta kulukeskusena, võidab argumendi.

## Antimustrid ja lõksud

- **Häirimine kõige peale.** Iga anomaalia kohta kutsumine õpetab reageerijaid häireid ignoreerima, nii et tegelikud intsidendid lipsavad läbi.
- **Põhjuspõhine kutsumine.** Sisemiste põhjuste, mitte kasutajasümptomite pealt häirimine ujutab valve müraga üle ja jätab uudsed rikked märkamata.
- **Struktureerimata logid.** Vabatekstilogid, mida ei saa päringutega pärida ega korreleerida, sunnivad intsidentide ajal aeglast, käsitsi grep'imist.
- **Kolm siloseeritud sammast.** Mõõdikud, logid ja jäljed ühendamata tööriistades ilma jagatud ID-deta takistavad sündmuse otsast lõpuni jälgimist.
- **Armatuurlaudade metsastumine.** Sadu kureerimata armatuurlaudu tähendab, et keegi ei tea, milline neist näitab, kas süsteem on terve.
- **Kardinaalsuse kokkuvarisemine.** Kõrge kardinaalsusega väljade eemaldamine kulu säästmiseks eemaldab täpselt andmed, mida on vaja kitsaste probleemide silumiseks.
- **Tarnijalukustus.** Patenteeritud agendid kõikjal teevad taustasüsteemi vahetamise keelavalt kalliks ja hoiavad teie andmeid pantvangis.

## Küpsusmudel

**Tase 1, algatamine.** Jälgitavus on ad hoc ja reaktiivne. Põhilised kättesaadavuskontrollid ja struktureerimata logid elavad üksikutes masinates, silumine tähendab serveritesse sisselogimist grep'imiseks ja jagatud telemeetriat ei ole. Häired on mürarikkad, põhjuspõhised ja sageli ignoreeritud, nii et tegelikud intsidendid ilmnevad kasutajate kaebuste, mitte signaalide kaudu.

**Tase 2, arendamine.** Ilmuvad põhilised praktikad, kuid need varieeruvad meeskondade vahel. Mõned teenused suruvad mõõdikuid ja logisid keskkohta, olemas on mõned armatuurlauad ja läve häired, kuid logid on ainult poolstruktureeritud ning jäljed puuduvad või on osalised. Korrelatsioon teenuste vahel on käsitsi ja see, kas insener saab päringut otsast lõpuni jälgida, sõltub sellest, millised meeskonnad juhtuvad kaasatud olema.

**Tase 3, standardimine.** Instrumenteerimine on dokumenteeritud ja jõustatud organisatsiooni ulatuses. OpenTelemetry üle teenuste levitatud jäljendi- või korrelatsiooni-ID-ga, struktureeritud logimine järjepidevate väljanimedega, hajutatud jälgimine, kureeritud kuldsete signaalide armatuurlauad ja SLO-põhine sümptomihäirimine on standard, mida iga meeskond järgib. Iga kutse viitab käsiraamatule ja seostub SLO-ga ning valve on jätkusuutlik, mitte läbipõlemise allikas.

**Tase 4, juhtimine.** Jälgitavuse maastikku ennast mõõdetakse ja kontrollitakse lähtetasemete vastu. Jälgite instrumenteerimise katvust ja jälje konteksti levitamise määra üle teenuste, tegutsetud versus ignoreeritud kutsete osa, keskmist tuvastus- ja lahendusaega, SLO saavutamist ja veaeelarve põlemist ning telemeetriakulu teenuse kohta eelarve vastu. Lünki ja häirete müra viiakse andmetega selgesõnaliste sihtide poole alla, valimi täpsust kontrollitakse, et vea- ja aeglase saba kirjed ellu jääksid, ning katvuse ja säilitamise jätkamise-või-mitte otsused tehakse tõendite, mitte arvamuse põhjal.

**Tase 5, orkestreerimine.** Jälgitavust täiustatakse pidevalt ja see on lõimitud üle organisatsiooni. Kõrge kardinaalsusega, sündmusrikas telemeetria võimaldab suvalise viilu ad hoc uurimist, häirimine on SLO põlemiskiirusest juhitud minimaalse müraga ning valim ja säilitamine kohanduvad muutuva kulu ja riskiga. Telemeetria toidab mahutavuse planeerimist, turbetuvastust ja tooteotsuseid rutiinselt ning platvorm häälestab oma signaale, eelarveid ja katvust uuesti, kui süsteem, ohupilt ja regulatiivsed kohustused nihkuvad.

## Arutelumõtted

- Kus on õige tasakaal telemeetria täpsuse ja kulu vahel teie kõige kriitilisemate teenuste jaoks?
- Kuidas otsustate, mis väärib kutset versus piletit versus ainult armatuurlaua kannet?
- Milline on teie strateegia korrelatsiooni-ID-de levitamiseks meeskondade vahel, kes ei jaga koodibaasi ega väljalasketsüklit?
- Kuidas säilitate kõrge kardinaalsusega silumisvõimsuse, täites samal ajal privaatsuse ja andmeminimeerimise nõudeid?
- Kas jälgitavustööriistad peaksid olema tsentraalselt kohustatud või meeskonna kaupa valitud ja millised on tagajärjed mõlemal juhul?
- Kuidas näitaksite audiitoritele, et teie telemeetria on täielik ja rikkumist näitav?

## Põhijäreldused

- Seire tuvastab teadaolevaid probleeme; jälgitavus laseb teil uurida tundmatuid uut koodi tarnimata.
- Mõõdikud, logid ja jäljed on kõige väärtuslikumad, kui need on korreleeritud jagatud identifikaatoritega, mitte siloseeritud.
- Standardiseerige OpenTelemetryle ja struktureeritud logimisele, et püsida tarnijaneutraalne ja teisaldatav üle pikkade süsteemi eluaegade.
- Häirige kasutajale nähtavate sümptomite pealt SLO põlemiskiiruste kaudu, tehke iga kutse tegutsemist võimaldavaks ja kärpige müra halastamatult.
- Kureerige armatuurlauad selge terviklikkuse mudeli, nagu kuldsed signaalid, ümber, mitte näidake iga mõõdikut.
- Kõrge kardinaalsusega, sündmusrikas telemeetria on see, mis teeb kitsaste tootmisprobleemide silumise võimalikuks.

## Viited ja lisalugemine

- Charity Majors, Liz Fong-Jones, George Miranda, *Observability Engineering: Achieving Production Excellence*
- Cindy Sridharan, *Distributed Systems Observability*
- Betsy Beyer jt, *Site Reliability Engineering* (seire ja häirimise peatükid)
- Brendan Gregg, *Systems Performance: Enterprise and the Cloud*
- OpenTelemetry projekt, spetsifikatsioon ja dokumentatsioon (Cloud Native Computing Foundation)
- Google, *The Four Golden Signals* (Site Reliability Engineering, seire peatükk)
