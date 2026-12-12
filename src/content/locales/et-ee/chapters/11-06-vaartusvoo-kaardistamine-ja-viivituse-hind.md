# 11.6 Väärtusvoo kaardistamine ja viivituse hind

## Ülevaade ja motivatsioon

Küsige kümnelt tarnemeeskonna inimeselt, kuhu aeg ideest kuni tulemuseni tootmises kaob, ja saate kümme erinevat oletust. Enamik neist on valed ja enamik on optimistlikud. Põhjus on selles, et igaüks näeb selgelt oma sammu, kuid sammudevahelist ootamist üldse mitte. Arendaja teab, et funktsiooni kodeerimine võttis kaks päeva. Keegi ei jälgi üheteistkümmet päeva, mille see seejärel veetis ülevaatuse järjekorras, testikeskkonna broneeringus, muudatuste kinnitamise nõukogus ja väljalaskeaknas. Töö tehakse tundidega ja kaotatakse järjekordades. See peatükk annab teile kaks läätse, et näha kogu pilti ja selle põhjal tegutseda: [väärtusvoo kaardistamine](https://en.wikipedia.org/wiki/Value-stream_mapping), mis teeb voo ideest väärtuseni nähtavaks, ja [viivituse hind](https://en.wikipedia.org/wiki/Cost_of_delay), mis paneb ootamisele majandusliku hinna, nii et saate prioriseerida rahaga, mitte arvamustega.

Need kaks läätse täiendavad 11. osa ülejäänud osa. Peatükk 11.1 kirjeldab avastustorustikku, mis otsustab, mida ehitada, ja peatükk 11.2 kirjeldab tarnetorustikku, mis selle välja saadab. Väärtusvoo kaardistamine ulatub üle mõlema, käsitledes kogu teed esimesest mõttest mõõdetud tulemuseni ühe süsteemina, mida tuleb näha ja parandada. Peatükk 11.3 annab teile järjekordade matemaatika; see peatükk annab teile praktika, kuidas leida, kus need järjekorrad teie organisatsioonis tegelikult tekivad ja mis need maksavad. Kus 11.4 (OKR-id) ja 11.5 (KPI-d) ütlevad, milline näeb hea välja, ütleb viivituse hind, millises järjekorras seda taga ajada.

Suurte meeskondade jaoks on tasu tohutu. Koordineerimine kümnete meeskondade vahel korrutab üleandmised ja iga üleandmine on koht, kus töö ootab. Ettevõtte keskkonnas võib funktsioon ületada tootemeeskonna, platvormimeeskonna, turvaülevaatuse ja väljalaskehalduse funktsiooni, enne kui see kliendini jõuab, ja ootamine nende rühmade vahel ületab tavaliselt nende sees tehtava töö. Valitsuses pühendavad mitmeaastased programmid avalikku raha seadusega kehtestatud tähtaegade vastu ning kaardistamata väärtusvoog peidab nii raiskamise kui riski kulutuse eest vastutavate inimeste eest. Voo nähtavaks tegemine ja viivituse ausalt hindamine on viis, kuidas suured organisatsioonid lõpetavad anekdootidega vaidlemise ja hakkavad otsustama tõendite põhjal.

## Põhiprintsiibid

- Vaadake kogu voogu ideest väärtuseni, mitte ainult sammu, mida te omate.
- Eraldage protsessiaeg (päris töö) ooteajast (puhas viivitus); vahe on teie võimalus.
- Mõõtke voo tõhusust ja oodake, et see on enne parandamist šokeerivalt madal.
- Leidke üks kitsaskoht, mis valitseb läbilaskevõimet, ja lõpetage mujal optimeerimine.
- Hinnake viivitust rahas, nii et prioriteet muutub majandusotsuseks, mitte mahuvõistluseks.
- Järjestage töö viivituse hinna jagatud kestusega, mitte selle järgi, kes valjemini vaidleb.
- Käsitlege väärtusvoo juhtimist käimasoleva praktikana, mitte ühekordse töötoana.

## Soovitused

### Kaardistage väärtusvoog ideest väärtuseni

[Väärtusvoog](https://en.wikipedia.org/wiki/Value_stream) on kogu sammude jada, mida teie organisatsioon täidab, et muuta taotlus toimetatud väärtuseks. Selle kaardistamine tähendab selle jada läbikäimist ja iga sammu, selle tegija ja iga sammu kohta kahe numbri üleskirjutamist: protsessiaeg (aeg, mil tööd aktiivselt tehakse) ja läbimisaeg (kogu kulunud aeg hetkest, mil samm võiks alata, kuni üleandmiseni, sealhulgas kogu ootamine). Tehke seda esindusliku tööüksuse kohta, hetkest, mil idee vastu võetakse, hetkeni, mil selle mõju tootmises mõõdetakse. Kaasake peatüki 11.1 avastussammud ja peatüki 11.2 tarnesammud. Tulemus on üks diagramm teie päris süsteemist, mitte sellest, mis on organisatsiooniskeemil.

Hoiduge kiusatusest kaardistada idealiseeritud protsessi. Kaardistage, mis tegelikult juhtus kolme või nelja hiljutise üksusega, kasutades oma tööriistade ajatempleid, mitte mälu. Otsite tõde ja tõde elab sammude vahelistes tühikutes. Esimesel korral, kui meeskond seda ausalt teeb, ütleb keegi alati mõne versiooni sõnadest „ma ei teadnud, et see seal nädala istus“. See reaktsioon on mõte. Te ei saa parandada voogu, mida pole kunagi tervikuna näinud.

### Eraldage protsessiaeg ooteajast ja arvutage voo tõhusus

Kui numbrid on käes, liitke need. [Voo tõhusus](https://en.wikipedia.org/wiki/Value-stream_mapping) on väärtust lisava aja suhe kogu läbimisaega: protsessiaegade summa jagatud kogu kulunud ajaga algusest lõpuni. Kui funktsioon võtab 40 tundi tegelikku tööd, kuid 20 tööpäeva voo läbimiseks, on selle voo tõhusus ligikaudu 40 jagatud 160-ga ehk 25 protsenti ja see oleks ebatavaliselt hea. Paljud päris vood jäävad 5 ja 15 protsendi vahele. Ülejäänu on puhas ootamine: töö, mis istub järjekorras, on blokeeritud sõltuvuse taga või on kellegi postkasti parkinud.

See number kujundab iga parendusvestluse ümber. Kui voo tõhusus on 15 protsenti, parandab töö enda 20 protsenti kiiremaks tegemine kogusummat vaid kolme punkti võrra, samal ajal kui pool ootamisest eemaldamine peaaegu kahekordistab teie kiirust. Meeskonnad üritavad instinktiivselt kiiremini kodeerida, kiiremini üle vaadata, kiiremini testida. Kaart ütleb teile, et hoob ei ole peaaegu kunagi tööetappides ja peaaegu alati nende vahelises ootamises. Ajage taga tühja ruumi, mitte kaste.

### Nimetage üleandmised ja ümbertöötlemise tsüklid

Kaks kaardil olevat struktuuri väärivad erilist tähelepanu. Üleandmised on punktid, kus töö liigub ühelt isikult või meeskonnalt teisele, ja igaüks neist on järjekord, kus üksus ootab, kuni järgmisel osapoolel on võimekust. Iga üleandmine kaotab ka konteksti, nii et vastuvõtja kulutab aega selle taastamisele, mida saatja juba teadis. Ümbertöötlemise tsüklid on nooled, mis lähevad tagasi: ebaõnnestunud test, mis tagastab koodi arendajale, tagasi lükatud muudatus, mis läheb tagasi ülevaatusnõukogule, täpsustus, mis saadab loo tagasi tootele. Ümbertöötlemise tsüklid on kahekordselt kallid, sest need tarbivad võimekust ja sest ümber töödeldud üksus liitub järjekorraga uuesti rea lõpus.

Lugege mõlemaid. Voog üheksa üleandmise ja kolme ümbertöötlemise tsükliga on voo tõhususelt kohutav, olenemata sellest, kui oskuslikud inimesed on, sest struktuur ise toodab ootamist. Üleandmiste vähendamine (andes meeskonnale otsast otsani omandi) ja ümbertöötlemise põhjuste kõrvaldamine (viies kvaliteedikontrollid varasemaks, vastavalt peatükile 11.2) edestab tavaliselt iga pingutust üksikute sammude kiirendamiseks.

### Leidke kitsaskoht ja austage piirangute teooriat

Igal väärtusvool on täpselt üks samm, mis piirab selle läbilaskevõimet, nii nagu toru kitsaim koht piirab voolu. [Piirangute teooria](https://en.wikipedia.org/wiki/Theory_of_constraints), Eliyahu Goldratti oma, annab teile selleks distsipliini: tuvastage piirang, kasutage seda ära (veenduge, et see ei ole iial jõude ja ei tööta iial valel asjal), allutage sellele kõik muu (ärge toitke seda kiiremini, kui see suudab omastada), tõstke seda (lisage võimekust) ja siis korrake, sest piirang on liikunud. Otsustav ja vastuintuitiivne reegel on see, et mis tahes muu sammu kui piirangu parendamine ei paranda midagi. Mittekitsaskoha sammu kiirendamine lihtsalt kuhjab varusid kitsaskoha ette kiiremini.

Leidke oma piirang kaardilt: see on samm, mille ees on pikim ja püsivaim järjekord. Tarkvaras on see sageli jagatud, spetsialiseeritud ressurss, nagu üksik turvaülevaatuse funktsioon, üksik andmebaasiekspert või napp testikeskkond. Kui te seda teate, kaitske seda. Ärge laske sel jõudeolekus sisendit oodata, ärge pange seda tegema tööd, mida odavam samm saaks teha, ja mõelge hoolikalt, enne kui optimeerite midagi selle ees või taga. Kogu süsteem liigub selle ühe sammu tempos.

### Kasutage viivituse hinda majandusliku prioriseerimise jaoks

Viivituse hind on raha, mille te kaotate või ei teeni iga ajaühiku eest, mil tööd pole veel toimetatud. See on „hiljem“ majanduslik kaal. Funktsioon, mis teeniks 100 000 dollarit kuus, viivitatud kahe kuu võrra, maksab 200 000 dollarit, olenemata sellest, kas see number kunagi eelarves ilmub. Selle selgesõnaliseks tegemine on kõige võimsam vastumürk „kõik on esimene prioriteet“ patoloogiale, mis vaevab suuri mahajäämusi. Kui iga sidusrühm nõuab, et nende üksus on kiireloomuline, ei saa te seda mahuga lahendada; lahendate selle, küsides igalt neist „mis maksab meile kuu viivitust?“ ja pannes vastused kõrvuti.

Viivituse hinna hindamine ei nõua täpsust. Ligikaudne arv, mille on kokku leppinud inimesed, kes väärtust mõistavad, edestab vale konsensust, et kõik loeb võrdselt. Kaaluge kolme komponenti: väärtus ise (tulu, kulude kokkuhoid, riski vähendamine), ajatundlikkus (kas väärtus kaob, kui ootame?) ja mis tahes kõva tähtaeg (määrus, leping, hooajaline aken). See seostub otse peatüki 10.15 hindamise ja prognoosimise distsipliiniga: te prognoosite ohus olevat väärtust, mitte ainult pingutust. Number ei pea olema dollarini õige. See peab olema piisavalt õige, et muuta järjekorda, milles te töötate.

### Järjestage CD3 ja kaalutud lühima töö esimesena abil

Viivituse hind ütleb teile, mis on kallis viivitada, kuid see ei ütle iseenesest, mida kõigepealt teha, sest äärmiselt väärtuslik üksus, mis võtab kuus kuud, võib olla halvem esimene valik kui mõõdukalt väärtuslik, mille saate sel nädalal lõpetada. Reegel, mis selle lahendab, on viivituse hind jagatud kestusega, kirjutatud CD3. Arvutate iga üksuse viivituse hinna, jagate selle üksuse kestusega ja teete kõrgeima suhtega kõigepealt. See on [kaalutud lühima töö esimesena](https://en.wikipedia.org/wiki/Weighted_shortest_job_first) (WSJF) tarkvararakendus, ajastamistulemus, mis tõestab, et viivituse hinna jagamine töö pikkusega minimeerib kogu töö järjekorra majandusliku kogukulu.

Teadmine, mida WSJF kodeerib, on see, et lühikesed, väärtuslikud tööd peaksid järjekorrast mööda hüppama, sest nende kiire lõpetamine vabastab järjekorra ja käivitab nende väärtuse varem, samal ajal kui peaaegu mitte midagi muud ei viivita. Pikk töö, olgu see kui tahes väärtuslik, hoiab kinni kõike enda taga. Praktikas hindate viivituse hinda ja kestust lihtsatel suhtelistel skaaladel, arvutate suhte ja laske sel oma mahajäämust järjestada. Raamistik, mida paljud skaleeritud organisatsioonid kasutavad, väljendab WSJF-i kui viivituse hinda (ehitatud ärilisest väärtusest, ajakriitilisusest ning riski või võimaluse võimaldamisest) jagatud töö suurusega, mis on sama idee nimega komponentidega.

### Lugege iga üksuse kiireloomulisuse profiili

Mitte kõik viivituse kulud ei käitu ajas ühtemoodi ja kuju loeb sama palju kui suurus. Kiireloomulisuse profiil kirjeldab, kuidas viivituse hind muutub, kui ootate. Mõni väärtus on ligikaudu lineaarne: kaotate umbes sama summa iga nädal määramata ajani. Mõnel on kindel kuupäev, astmefunktsioon, kus viivitus ei maksa midagi kuni tähtajani ja siis väga palju korraga (regulatiivne üleminek, lepinguline käivitamine). Mõni hääbub: turuaken või konkurentsieelis esimesena liikujana, mis on praegu varanduse väärt ja kuue kuu pärast vähe. Ja mõni on peaaegu lame, sama väärt, millal te ka ei tarni.

Profiili tundmine muudab teie järjestust. Järsult hääbuva väärtusega üksus peaks minema kohe, enne kui väärtus erodeerub. Kindla kuupäevaga üksus võib oodata, kuni jääb just piisavalt ettevalmistusaega, siis ei tohi see libiseda. Oma suuremate algatuste kiireloomulisuse profiili joonistamine, isegi ligikaudselt, ütleb teile mitte ainult kui palju viivitus maksab, vaid millal kulu maandub, mis on täpselt see, mida vajate vaidluse all ajastamiseks.

### Siduge voomõõdikud DORA ja Little'i seadusega

Väärtusvoo kaardistamine toodab neli jooksvat voomõõdikut, mida tasub pidevalt jälgida: läbimisaeg (kulunud aeg algusest valmimiseni), tsükliaeg (kulunud aeg konkreetse etapi jaoks, sageli aktiivne tarneosa), pooleli olev töö (WIP, pooleli olevate üksuste arv) ja läbilaskevõime (ajaühikus lõpetatud üksused). Neid seob peatüki 11.3 Little'i seadus: keskmine läbimisaeg võrdub keskmise WIP-iga jagatud keskmise läbilaskevõimega. See võrrand on teie praktilisim hoob, sest see ütleb, et kui te ei saa läbilaskevõimet kergesti tõsta, saate läbimisaega kohe lühendada WIP-i vähendamisega. Vähem alustamine lõpetab rohkem.

Need voomõõdikud seostuvad ka ülespoole [DORA](https://en.wikipedia.org/wiki/DevOps_Research_and_Assessment) mõõdikutega (DevOps Research and Assessment programmist): juurutuse sagedus, muudatuste läbimisaeg, muudatuste ebaõnnestumise määr ja teenuse taastamise aeg. Muudatuste läbimisaeg on viil teie väärtusvoost ja kaardistamine näitab, milliseid samme rünnata selle parandamiseks. Käsitlege DORA-t tulemustabelina ja väärtusvoo kaarti diagnostikana, mis skoori selgitab, sidudes mõlemad peatüki 1.10 inseneeria tõhususe vaatega.

### Hallake järjekordi, partii suurust ja WIP-i tahtlikult

Järjekorrad, mille kaardil leidsite, on kohad, kus läbimisaeg sünnib, ja peatükk 11.3 selgitab, miks need plahvatavad, kui kasutusmäär 100 protsendi poole tõuseb. Kaks hooba taltsutavad neid. Esimene on WIP piirangud: piirake igas etapis lubatud üksuste arvu, nii et tööd tõmmatakse ainult siis, kui on võimekust, mis lühendab otseselt läbimisaega Little'i seaduse kaudu ja paljastab kitsaskoha, selle asemel et peita seda alustatud-kuid-lõpetamata töö mäe alla. Teine on partii suurus: suured partiid (kvartaalne väljalase, hiiglaslik tõmbepäring, suur nõuete dokument) loovad pikki järjekordi, viivitavad tagasisidet ning tõstavad iga üleandmise kulu ja riski.

Väiksemad partiid voolavad kiiremini ja ennustatavamalt, mis on üks sügavamaid põhjusi, miks peatüki 11.2 tarnetorustik eelistab väikeseid, sagedasi, tagasipööratavaid muudatusi. Partii suuruse vähendamine ja WIP piiramine on kaks kõige usaldusväärsemat, madalaima kuluga sekkumist, mida saate teha, sest need ründavad ootamist otse, mitte ei püüa tööd ennast kiiremaks teha.

## Kompromissid: plussid ja miinused

| Praktika | Plussid | Miinused |
|---|---|---|
| Väärtusvoo kaardistamine | Paljastab peidetud ootamise; joondab meeskonnad ühele pildile | Hetktõmmis võib vananeda; pingutus raisatud, kui tegevust ei järgne |
| Voo tõhususe mõõdik | Suunab pingutuse ootamisele, kus on hoob | Saab manipuleerida, määratledes ümber, mis loeb aktiivseks tööks |
| Piirangute teooria fookus | Koondab pingutuse sinna, mis tegelikult läbilaskevõimet liigutab | Poliitiliselt raske jätta mittekitsaskoha meeskonnad rahule |
| Viivituse hind | Muudab prioriteedi majanduseks; kahandab „kõik kiireloomuline“ | Hinnangud on ebakindlad ja neid saab vaidlustada või täis puhuda |
| CD3 / WSJF järjestamine | Minimeerib majandusliku kogu viivituse; eelistab kiireid võite | Vajab kahte hinnangut üksuse kohta; vale täpsuse risk |
| WIP piirangud | Lühendab läbimisaega kohe; paljastab kitsaskohad | Tundub sunnitud jõudeoleku moodi; kultuuriliselt vastupanu all |
| Väike partii suurus | Kiirem tagasiside, madalam risk muudatuse kohta | Kõrgem üksuse kohta lisakulu, kui automatiseerimine on nõrk |

Keskne pinge on mõõtmise pingutuse ja selle poolt sunnitud aususe vahel. Nii väärtusvoo kaardi kui viivituse hinna mudeli ehitamine võtab tööd ja mõlemaga saab manipuleerida või jätta need mädanema, kui organisatsioon ei ole tõsine. Rikkerežiim on kaardistamise töötuba, mis toodab ilusa diagrammi ja mitte ühtegi muudatust, või viivituse hinna number, mida iga sidusrühm täis puhub, kuni see on jälle tähenduseta. Lahendage see, sidudes praktika tegevuse ja väikese hulga jälgitavate voomõõdikutega. Kaarti tasub teha ainult siis, kui ründate kitsaskohta, mille see paljastab, ja viivituse hinna hinnangu üle tasub vaielda ainult siis, kui see tegelikult mahajäämust ümber järjestab. Täpsus ei ole eesmärk; parem otsus on.

## Küsimused meeskonnaga arutamiseks

1. **Kui kaardistaksime oma päris väärtusvoo ideest tootmiseni viimase kolme funktsiooni kohta, milline oleks meie voo tõhusus tegelikult ja kus on suurim ootamise kogum?** Enamik meeskondi pole seda iial arvutanud ja on vastusest šokeeritud, sest tööetapid, mida nad näevad, tunduvad hõivatud, samal ajal kui nendevaheline ootamine on nähtamatu. Tooge oma tööriistadest ajatemplid, mitte mälu, ja käige üks hiljutine üksus otsast otsani läbi, kirjutades iga sammu kohta protsessiaja ja kogu läbimisaja. Tõend, mida soovite, on üks suurim vahe selle vahel, millal töö oleks võinud liikuda ja millal see liikus. See vahe, mitte kellegi kiirus, on teie esimene siht ja selle valjusti nimetamine on tavaliselt piisav, et panna meeskond seda parandada tahtma.

2. **Kus on meie üks tõeline piirang ja kas me optimeerime kogemata kõike peale selle?** Piirangute teooria ütleb, et läbilaskevõimet valitseb ainult kitsaskoht, ometi valavad meeskonnad rutiinselt pingutust sammudesse, mis on juba kiired, sest need on sammud, mida nad kontrollivad. Otsige sammu, mille ees on pikim, püsivaim järjekord, ja olge aus, kas hiljutised parendused puudutasid seda või tegid lihtsalt mittekitsaskoha kiiremaks. Ebamugav, kuid väärtuslik järeldus on sageli see, et jagatud, napp ressurss (üks ülevaataja, üks keskkond, üks spetsialist) seab tempo kõigile ja selle ressursi kaitsmine ja tõstmine loeb rohkem kui mis tahes kohalik kiirendus mujal.

3. **Kui kaks sidusrühma ütlevad mõlemad, et nende töö on esimene prioriteet, kuidas me täna otsustame ja kas viivituse hind annaks meile teistsuguse järjekorra?** Praegu on vastus tõenäoliselt staaž, maht või see, kes kõige kõvemini eskaleeris, millest ükski ei peegelda majanduslikku väärtust. Tooge kaks tõeliselt vaidlustatud üksust ja proovige hinnata, isegi ligikaudselt, mis maksab kuu viivitust igaühele ja kui kaua kumbki võtab, siis arvutage viivituse hind jagatud kestusega. Mõte ei ole täpsetes numbrites, vaid vestluses, mida need sunnivad: sidusrühmad, kes peavad oma taotlusele viivituse hinna lisama, arutlevad äkki teisiti ja üksus, mis majanduselt võidab, ei ole sageli see, mis mahult võitis. Vaadake, mida see ruumiga teeb.

4. **Milliseid üleandmisi meie väärtusvoos võiksime eemaldada või ühendada ja kes peaks selleks kontrollist loobuma?** Iga üleandmine on järjekord ja konteksti kadu, seega ennustab üleandmiste arv sageli voo tõhusust paremini kui ükskõik millise meeskonna oskus, ometi püsivad üleandmised, sest need kodeerivad omandit, kinnitusõigusi ja kellegi vastutustunnet. Suure organisatsiooni jaoks on see koht, kus kaart muutub poliitiliseks: üleandmise ühendamine tähendab tavaliselt ühele meeskonnale otsast otsani omandi andmist ja kontrollifunktsioonilt palumist usaldada automatiseeritud värav käsitsi allkirja asemel. Tooge üleandmiseti ooteajad, ümbertöötlemise tsüklid, mida iga üleandmine käivitab, ja aus märkus, millised üleandmised on päris riskipõhjustel ja millised ajaloolise harjumuse tõttu. Ettevõtte ja valitsuse keskkonnas nimetage iga vaidlustatud üleandmise kontrolli omanik ja millised tõendid (läbitud automatiseeritud kontroll, auditijälg, delegeeritud volitus) laseksid neil selle eemaldamise vastu võtta, sest üleandmine, millest keegi loobuda ei taha, on püsiv maks teie läbimisajale.

5. **Kui kindlad me oleme viivituse hinna numbrites, mida me töö järjestamiseks kasutame, ja mis takistab iga sidusrühma lihtsalt omi täis puhumast?** Viivituse hind murrab „kõik on esimene prioriteet“ viigi ainult siis, kui hinnangud kannavad mingit distsipliini; hetkel, kui iga osapool õpib, et suurem number võidab, toodavad nad kõik suuremaid numbreid ja olete tagasi mahuvõistluses, mis kannab majanduskostüümi. Konkureeriv kaalutlus on, et täpsuse nõudmine tapab praktika, sest ligikaudsed arvud, milles on kokku leppinud väärtust mõistvad inimesed, on kogu mõte, seega vajate piisavalt rangust üksuste võrdlemiseks ilma vale täpsusega teeskledes. Tooge mõned päris hinnangud komponentideks jaotatuna (väärtus, ajakriitilisus, tähtaja surve) ja otsige neid, mis on kahtlaselt ümmargused või toestamata. Ettevõtte portfelli või avalikku raha kulutava valitsusprogrammi jaoks otsustage, kes vaidlustatud numbreid vahendab ja kas hinnanguid kontrollitakse hiljem realiseerunud tulemuste vastu, sest viivituse hinna mudel, mida keegi tegelikkuse vastu ei kalibreeri, on selline, millega kõik lõpuks manipuleerivad.

6. **Kas me tegelikult haldame pooleli olevat tööd ja partii suurust tahtlikult või laseme mõlemal ülespoole triivida, kuni läbimisaeg vaikselt kahekordistub?** Little'i seadus teeb hoova konkreetseks: läbimisaeg võrdub pooleli oleva tööga jagatud läbilaskevõimega, seega pikendab kontrollimatu WIP iga üksuse ootamist isegi siis, kui keegi ei tööta aeglasemalt, ja suured partiid võimendavad efekti, toppides kaardil leitud järjekorrad täis. Pinge on kultuuriline, sest WIP piiramine tundub sunnitud jõudeolek ja väikesed partiid tunduvad lisakuluna, seega meeskonnad vastanduvad mõlemale, kuigi need on odavaimad saadaolevad sekkumised. Tooge oma praegused WIP arvud etapi kohta, tüüpilised partii suurused (väljalase, tõmbepäring, nõuete dokument) ja nendega kaasnev läbimisaja trend. Suures või avalikus organisatsioonis siduge see väljalaske- ja muudatuste kinnitamise tempoga, mille külge olete lepinguliselt või protseduuriliselt seotud, sest kvartaalne väljalaskeaken või igakuine nõukogu võib teile suuri partiisid peale suruda ja selle piirangu nimetamine on esimene samm selle läbirääkimiseks väiksemaks.

## Sektori vaade

**Idufirma.** Käputäie inseneride ja vähese rajaga on teie väärtusvoog lühike, kuid teie piirang on tavaliselt inimene: üks asutaja, kes kinnitab kõike, või üks insener, kes omab juurutusi. Ärge käitage rasket kaardistamisharjutust; kulutage pool päeva viimaste funktsioonide jälgimisele ajatemplite järgi, leidke inimkitsaskoht ja delegeerige või partiistage selle ümber. Jätke ametlikud viivituse hinna mudelid vahele ja kasutage ligikaudset viivituse-hind-jagatud-kestusega järjestust, et lõpetada iganädalane „mida me järgmisena ehitame“ vaidlus, ja hoidke partiid pisikesed, et tagasiside püsiks kiire, kuni te alles õpite, mida turg soovib.

**Väikeettevõte.** Teil ei ole voomõõdikute spetsialisti ja eelarve on kitsas, seega toetuge tööriistadele, mille eest te juba maksate: tõmmake ajatemplid oma probleemijälgijast ja versioonihaldusest, mitte ostke väärtusvoo platvormi. Kaardistage üks esindusliku tööüksus, arvutage umbkaudne voo tõhusus ja ründake ühte suurimat ootamise kogumit, mis on sageli kinnitus, mis istub ühe hõivatud omaniku juures. Käsitlege viivituse hinda vestlusena, mitte ostetava arvutustabeli tootena, ja eelistage pooleli oleva töö ja partii suuruse vähendamist (mõlemad tasuta) mis tahes tööriistale, mis lubab voogu kuutasu eest visualiseerida.

**Suurettevõte.** Väärtus seisneb paljude meeskondade ülevaatamises, kus funktsioon ületab toote, platvormi, turvalisuse ja väljalaskehalduse ning rühmadevaheline ootamine ületab nende sees tehtava töö. Standardiseerige väärtusvoo kaardistamine korduvkasutatava praktikana, tehke viivituse hind jagatud kestusega ühiseks prioriseerimiskeeleks, et rühmad lõpetaksid mahuga vaidlemise, ning jõustage WIP piirangud ja väiksemad partiid, et paljastada päris piirang, mitte peita seda alustatud-kuid-lõpetamata töö alla. Siduge voomõõdikud DORA ja Little'i seadusega, nii et portfellil on üks diagnostika ja üks tulemustabel, ning pange valitsemine paika selle ümber, kes piirangut omab ja kes vaidlustatud viivituse hinnanguid vahendab.

**Riigisektor.** Hange reeglid, läbipaistvuskohustused ja avalik vastutus kujundavad iga valikut ning seadusega kehtestatud tähtaeg domineerib tavaliselt kõige muu kiireloomulisuse profiili. Kaardistage voog üle poliitika, inseneeria, turvaakrediteerimise ja operatsioonide, sest kõva piirang on sageli akrediteerimise või vastavuse värav kuudes mõõdetud järjekorraga ja selle tõstmine (ülevaatajate lisamine, tõendite kogumise liigutamine ülesvoolu) ostab rohkem kui mis tahes allavoolu kiirendus. Tehke väärtusvoo juhtimine püsipraktikaks regulaarse ülevaatusega, et järelevalveasutused saaksid auditeeritavaid tõendeid, et paraneb voog, mitte ainult kulutus, ja hinnake viivituse hinda avalikult, et avaliku raha järjestust saaks selgitada ja kaitsta.

## Näited

**Idufirma.** Viieteistkümne inimese idufirma jätab oma teekaarti pidevalt täitmata ja süüdistab inseneere. Pooleks päevaks väärtusvoo kaardistamise sessioon räägib teistsuguse loo: funktsioonid veedavad suurema osa oma elust ühe asutaja ootamisel, kes kinnitab iga disaini ja iga väljalaske. Voo tõhusus on alla 10 protsendi ja asutaja on piirang. Nad rakendavad piirangute teooriat otse: asutaja delegeerib disainikinnituse allapoole suurusläve, partiistab väljalasked igapäevasesse aknasse ad hoc kinnituste asemel ja teda ei toideta enam rohkemate otsustega, kui ta suudab teha. Läbimisaeg poolitub umbes kuuga, ilma uute palkamisteta. Seejärel võtavad nad mahajäämuse jaoks kasutusele lihtsa viivituse-hind-jagatud-kestusega järjestuse, mis lõpetab vaikselt iganädalase vaidluse selle üle, mida ehitada.

**Suurettevõte.** Suur pank kaardistab kliendile suunatud muudatuse väärtusvoo ja leiab, et see ületab üheksa meeskonda läbimisajaga üksteist nädalat, millest umbes kuus päeva on tegelik töö. Ülejäänu on järjekorrad: igakuine turvaülevaatus, iganädalane muudatuste kinnitamise nõukogu ja päevades mõõdetud keskkonnabroneeringud. Selle asemel, et suruda meeskondi kiiremini töötama, ründab pank ootamist: see viib turvaülevaatuse varasemaks ja automatiseerib selle enamiku (vastavalt peatükile 11.2), muudab iganädalase nõukogu madala riskiga muudatuste jaoks kergeks püsikinnituseks ja piirab WIP-i, et meeskonnad lõpetaksid enne rohkem alustamist. Viivituse hinnast saab portfelli prioriseerimiskeel, mis kahandab igavese „kõik on kriitiline“ mahajäämuse järjestatuks, ja muudatuste läbimisaeg (DORA mõõdik) langeb üheteistkümnelt nädalalt alla kahe.

**Riigisektor.** Riiklik maksuamet käitab mitmeaastast moderniseerimist seadusega kehtestatud tähtaja all. Juhtkond ei näe, kus avalik raha edu ostab, sest programm raporteerib tegevust, mitte voogu. Amet kaardistab oma väärtusvoo üle poliitika, inseneeria, turvaakrediteerimise ja operatsioonide ning avastab, et akrediteerimine on kõva piirang kuudes mõõdetud järjekorraga. See käsitleb akrediteerimist kitsaskohana, mida tõsta, lisades personali ja viies tõendite kogumise ülesvoolu, nii et üksused saabuvad ülevaatuseks valmis. See hindab viivituse hinda iga mandaadi kiireloomulisuse profiili abil: kindel seadusandlik tähtaeg domineerib järjestust, samal ajal kui lameda väärtusega korrastustöö ootab. Väärtusvoo juhtimisest saab püsipraktika kvartaalse ülevaatusega, andes järelevalveasutustele auditeeritavaid tõendeid, et paraneb voog, mitte ainult kulutus.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Nende praktikate tulu tuleb nähtamatu ootamise muutmisest varem toimetatud väärtuseks. Kui voo tõhusus on 15 protsenti, on enamik teie läbimisajast raiskamine, mille eest te juba maksate aeglasema tagasiside, hilisema tulu ja sidusrühmade näol, kes kaotavad usu teekaardisse. Ootamise eemaldamine on peaaegu tasuta võrreldes palkamisega: WIP piirangud, väiksemad partiid, varasem turvaülevaatus ja delegeeritud kinnitus maksavad vähe ja poolitavad sageli läbimisaja. Iga eemaldatud läbimisaja nädal on nädal ettepoole tõmmatud väärtust ja viivituse hind laseb teil seda kasu mõõta sama rahaga, mida teie juhtkond juba jälgib.

Viivituse hinna järgi prioriseerimisel on oma selge tulu: CD3 või WSJF abil järjestades minimeerite tõestatult kogu majandusliku viivituse üle kogu mahajäämuse, mis tähendab, et samad meeskonnad, töötades samu tunde, toimetavad rohkem väärtust lihtsalt asju paremas järjekorras tehes. See on odavaim saadaolev parendus, sest see ei nõua üldse uut võimekust. Kasutuselevõtu kulu on tagasihoidlik ja enamasti ühekordne: mõned kaardistamissessioonid, kerge viivituse hinna mudel ja distsipliin jälgida käputäit voomõõdikuid. Jooksev kulu on aus kaardi ajakohasena hoidmine ja viivituse hinnangute täis puhumise vastu seismine.

Hooletusse jätmise kulu kuhjub vaikselt. Kaardistamata vood kogunevad üleandmisi ja ümbertöötlemise tsükleid, mille eest keegi ei vastuta, mahuga prioriseeritud mahajäämused triivivad väärtusest eemale ning organisatsioon planeerib keskmiste ümber, samal ajal kui järjekorrad plahvatavad täieliku kasutusmäära lähedal (peatükk 11.3). Juhtkonnale juhtumi esitamiseks siduge need praktikad mõõdikutega, mida nad juba jälgivad: DORA muudatuste läbimisaeg, läbilaskevõime ja kvartalis toimetatud väärtus. Raamistage väärtusvoo juhtimine diagnostikana, mis neid numbreid selgitab, ja viivituse hind majandusloogikana, mis neid parandab.

## Antimustrid ja lõksud

- **Kaardista ja unusta:** töötoas toodetud lihvitud väärtusvoo diagramm, mis ei too päris vookäigu muutust.
- **Mittekitsaskohtade optimeerimine:** juba kiirete sammude kiirendamine, mis lihtsalt kuhjab varusid päris piirangu ette.
- **Arbuusi voomõõdikud:** rohelised töölauad (kõrge läbilaskevõime), mis peidavad punast tegelikkust (tohutu WIP ja pikenev läbimisaeg).
- **Viivituse hinna inflatsioon:** iga sidusrühm määrab hiiglasliku numbri, taastades „kõik on esimene prioriteet“ viigi, mida üritasite murda.
- **Kestuse pimedus:** järjestamine puhtalt väärtuse järgi ja väärtusliku kuuekuulise töö alustamine kümne kiire võidu ees, ignoreerides CD3-d.
- **Kiireloomulisuse profiili eiramine:** hääbuva väärtusega üksuse ja lameda väärtusega üksuse käsitlemine vahetatavatena ning vale üksuse tarnimine esimesena.
- **Kohaliku tõhususe jumaldamine:** iga meeskonna hoidmine 100 protsenti hõivatuna, mis maksimeerib järjekordi ja läbimisaega, mitte voogu.
- **Suurte partiide väljalasked:** muudatuste kimpudesse sidumine harvadeks, suurteks väljalaseteks, mis pikendavad järjekordi, viivitavad tagasisidet ja tõstavad iga väljalaske riski.
- **Ainult keskmiste planeerimine:** keskmise läbimisaja kasutamine ja varieeruvuse eiramine, siis pika saba üllatav ilmumine (peatükk 11.3).

## Küpsusmudel

- **Tase 1, algatamine:** Keegi ei näe otsast otsani voogu. Prioriteet seatakse mahu, staaži või eskaleerimise järgi ja „kõik on esimene prioriteet“ on norm. Sammudevaheline ootamine on nähtamatu ning parendusjõupingutus maandub, kus iganes meeskond end hõivatuna tunneb, tavaliselt mitte piirangul. Keegi ei eralda protsessiaega ooteajast, nii et järjekorra tohutud kogumid jäävad märkamata ja hindamata.
- **Tase 2, arendamine:** Meeskond või kaks on kaardistanud vähemalt ühe väärtusvoo ja oskavad osutada suurimatele järjekordadele ja ligikaudsele voo tõhususele. Mõnda voomõõdikut (läbimisaeg, WIP) jälgitakse taskutes ja prioriseerimine arvestab mõnikord väärtust, kuid praktika on meeskondade vahel ebajärjekindel: viivituse hind on mitteametlik, kaart on ühekordne artefakt ja iga rühm teeb seda omal viisil, kui üldse.
- **Tase 3, standardimine:** Väärtusvoo kaardistamine on dokumenteeritud, korduvkasutatav praktika, mida kasutatakse organisatsiooni ulatuses, piirang on tuvastatud ja kaitstud vastavalt piirangute teooriale ning WIP piirangud ja väiksemad partiid on jõustatud standard, mitte kohalikud katsetused. Viivituse hind jagatud kestusega (CD3 või WSJF) on kokku lepitud viis mahajäämuste järjestamiseks meeskondade vahel ning voomõõdikud seostuvad selgesõnaliselt DORA-ga, kasutades läbimisaja, tsükliaja, WIP ja läbilaskevõime ühist määratlust.
- **Tase 4, juhtimine:** Voogu mõõdetakse ja kontrollitakse andmetega lähtetasemete vastu. Voo tõhusust, läbimisaega, WIP-i, läbilaskevõimet ja DORA muudatuste läbimisaega jälgitakse pidevalt kokkulepitud sihtide vastu, kontrollpiiridega, mis märgivad, kui voog triivib. Viivituse hinna hinnangud on kalibreeritud realiseerunud tulemuste vastu, nii et inflatsioon tabatakse, piirangu järjekorda jälgitakse päris numbritega ning protsessimuudatuste jätkamise-või-peatamise otsused tehakse tõendite, mitte arvamuste põhjal.
- **Tase 5, orkestreerimine:** Väärtusvoo juhtimine on pidev, organisatsioonis integreeritud ja kohanduv. Kiireloomulisuse profiilid informeerivad järjestust, piirangut tõstetakse ja tuvastatakse uuesti, kui see liigub, viivituse hinna mudeleid täpsustatakse päris tulemustest ning kaardistamine, prioriseerimine ja järjekordade haldamine toidavad üksteist ja laiemat portfelli. Organisatsioon tasakaalustab voogu ümber, kui tingimused nihkuvad, ja suudab parendust tõestada auditeeritavate tõenditega.

## Arutelumõtted

1. Milline on teie praegune voo tõhusus ja kui te eemaldaksite poole ootamisest, mitte ei kiirendaks tööd, kui palju kiirem te oleksite?
2. Kus on teie üks tõeline piirang praegu ja mida oleks vaja, et hoida seda iial jõudeolekust või tööst, mida odavam samm saaks teha?
3. Teie viie parima mahajäämuse üksuse puhul, mis maksab kuu viivitust igaühele ja kas viivituse hinna jagatud kestusega järjestamine muudab järjekorda?
4. Milline teie suurematest algatustest omab hääbuvat kiireloomulisuse profiili ja kas teil on risk see tarnida pärast seda, kui suurem osa selle väärtusest on juba aurustunud?
5. Kui te lõikaksite WIP-i homme pooleks, mida Little'i seadus teie läbimisajast ennustaks ja millist kultuurilist vastupanu peaksite proovimiseks ületama?
6. Kui suur on teie tüüpiline partii (väljalase, tõmbepäring, nõuete dokument) ja mida selle poolitamine teeks teie tagasiside kiirusele ja muudatuse kohta riskile?

## Põhijäreldused

- Kaardistage kogu voog ideest väärtuseni ja arvutage voo tõhusus; sammudevaheline ootamine, mitte nende sees tehtav töö, on see, kus teie hoob elab.
- Leidke üks piirang ja austage piirangute teooriat: mis tahes muu sammu optimeerimine ei paranda midagi ja toidab kitsaskohta lihtsalt kiiremini.
- Tehke viivituse hinnad rahas selgesõnaliseks, et võita „kõik on esimene prioriteet“, ja lugege iga üksuse kiireloomulisuse profiili, et teada, millal kulu maandub.
- Järjestage viivituse hinnaga jagatud kestusega (CD3 või WSJF), et minimeerida majanduslikku kogu viivitust, lastes lühikesel, väärtuslikul tööl järjekorrast mööda hüpata.
- Hallake järjekordi WIP piirangute ja väikeste partiidega, siduge oma voomõõdikud DORA ja Little'i seadusega ning käitage väärtusvoo juhtimist käimasoleva praktikana.

## Viited ja lisalugemine

- Donald G. Reinertsen, *The Principles of Product Development Flow: Second Generation Lean Product Development*
- Eliyahu M. Goldratt ja Jeff Cox, *The Goal: A Process of Ongoing Improvement*
- Mike Rother ja John Shook, *Learning to See: Value Stream Mapping to Add Value and Eliminate Muda*
- Karen Martin ja Mike Osterling, *Value Stream Mapping: How to Visualise Work and Align Leadership for Organizational Transformation*
- Mik Kersten, *Project to Product: How to Survive and Thrive in the Age of Digital Disruption with the Flow Framework*
- Nicole Forsgren, Jez Humble ja Gene Kim, *Accelerate: The Science of Lean Software and DevOps*
- Dean Leffingwell, *SAFe 5.0 Distilled: Achieving Business Agility with the Scaled Agile Framework*
