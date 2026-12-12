# 3.3 Hajussüsteemid

## Ülevaade ja motivatsioon

[Hajussüsteem](https://en.wikipedia.org/wiki/Distributed_computing) on iga süsteem, mille komponendid töötavad rohkem kui ühel masinal ja koordineeruvad üle võrgu. Hetkel, mil ületate võrgus protsessipiiri, pärite karme tõdesid, mida ühes protsessis lihtsalt pole. Võrk on ebausaldusväärne ja selle latentsus kõigub. Sõnumid võivad kaduda, dubleeruda, hilineda või ümber järjestuda. Kaugkomponendid ebaõnnestuvad omaette. Ühist kella pole. Klassikalised „[hajutatud andmetöötluse eksiarvamused](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing)“ (võrk on usaldusväärne, latentsus on null, ribalaius on lõpmatu, topoloogia ei muutu kunagi) nimetavad täpselt need eeldused, mis põhjustavad katkestusi. Teie töö on nende tegelikkuste jaoks algusest peale kavandada, mitte neid intsidendi ajal uuesti avastada.

Suurele organisatsioonile pole hajutamine valikuline. Iga süsteem, mis teenindab riiklikku või globaalset mahtu, ühendab mitut osakonda või vajab kõrget kättesaadavust, ulatub üle paljude masinate, andmekeskuste ja sageli piirkondade. Suurettevõtted käitavad hajutatud tehingusüsteeme, sündmustorusid ja mitme piirkonna juurutusi. Riigiasutused käitavad asutustevahelisi lõiminguid, kus iga asutus omab oma süsteeme ja keegi ei kontrolli tervikut. Siin ilmneb vahe vastupidava ja hapra kavandi vahel pealkirjadesse jõudvate katkestuste, saamata jäänud toetuste ja regulatiivsete tagajärgedena. Selle peatüki tehnikad (järjepidevuse arutlus, [idempotentsus](https://en.wikipedia.org/wiki/Idempotence), korduskatsed taganemisega, [kaitselülitid](https://en.wikipedia.org/wiki/Circuit_breaker_design_pattern), [saagad](https://en.wikipedia.org/wiki/Long-running_transaction) ja hajutatud jälgitavus) on teie standardsed kaitsed.

Hajussüsteemide raskeim osa on see, et rikked on osalised ja katkendlikud. Ühe masina programm kas töötab või jookseb kokku. Hajussüsteem võib olla pooltöötav: mõned päringud õnnestuvad, mõned aeguvad ja mõned kaovad vaikselt, kõik korraga. See peatükk keskendub arutlusele ja mustritele, mis lasevad suurel meeskonnal ehitada süsteeme, mis halvenevad graatsiliselt ja jäävad osalise tõrke korral arusaadavaks.

## Põhiprintsiibid

- **Võrk pole usaldusväärne.** Kavandage iga kaugsuhtlus eeldusel, et see võib olla aeglane, ebaõnnestuda, dubleeruda või ümber järjestuda.
- **Jaotuse ajal ei saa olla täiuslikku järjepidevust ja täiuslikku kättesaadavust.** Valige teadlikult suhtluse kaupa (CAP/PACELC) ja pidage meeles, et latentsus on kulu ka ilma jaotuseta.
- **Tehke operatsioonid idempotentseks.** Kui operatsiooni saab turvaliselt korrata, muutub enamik hajutatud rikete käsitlemist lahendatavaks.
- **Iga kaugkutse vajab ajalõppu.** Piiramata ootamine muudab ühe aeglase sõltuvuse kogu süsteemi katkestuseks.
- **Eelistage lõplikku järjepidevust seal, kus äri lubab, kuid tehke see selgeks.** Kasutajad ja audiitorid peavad mõistma, millal nad võivad aegunud andmeid näha.
- **Isoleerige rikked.** Vaheseinad ja kaitselülitid takistavad ühe rikkis komponendi kaskaadi kõigisse.
- **Te ei saa siluda seda, mida ei näe.** Hajutatud vood vajavad korreleeritud jälitamist, mõõdikuid ja logisid üle iga hüppe.
- **„Täpselt üks kord edastamine“ on müüt; täpselt üks kord *töötlemine* on inseneerisaavutus.** Kavandage vähemalt-üks-kord edastamise jaoks koos dubleerimise eemaldamisega.

## Soovitused

### Arutlege järjepidevuse üle CAP ja PACELC abil

[CAP teoreem](https://en.wikipedia.org/wiki/CAP_theorem) ütleb, et võrgu jaotuse ajal peab süsteem valima järjepidevuse (iga lugemine näeb viimast kirjutust) ja kättesaadavuse (iga päring saab vastuse) vahel. [PACELC](https://en.wikipedia.org/wiki/PACELC_design_principle) lisab teise vahetuse: **E**lse (muidu, kui jaotust pole) vahetate ikka **L**atentsust **C**onsistency (järjepidevuse) vastu. Ärge lööge seda kogu süsteemi sildiks. Otsustage operatsiooni kaupa. Panga saldoülekanne vajab tugevat järjepidevust ja pigem keeldub, kui riskib topeltkulutamisega. Sotsiaalvoog või tootevaatamiste loendur võib kättesaadavuse ja kiiruse vastu aegumist aktsepteerida. Kirjutage üles, millist järjepidevusmudelit iga andmevoog kasutab (tugev, põhjuslik, loe-oma-kirjutusi või lõplik), et keegi ei eeldaks garantiid, mida süsteem tegelikult ei paku.

### Ehitage idempotentsus, ajalõpud, korduskatsed ja taganemine koos

Käsitlege neid nelja tehnikat ühe paketina. Andke igale kaugoperatsioonile **ajalõpp**, et rippuv sõltuvus ei saaks lõimu igaveseks blokeerida. Rikke korral **proovige uuesti**, kuid ainult operatsioone, mida on turvaline korrata. Turvaline korrata tähendab **idempotentne**: andke igale päringule ainulaadne võti ja laske vastuvõtjal duplikaadid eemaldada, et korratud „debiteeri kaart“ ei võtaks raha kaks korda. Hajutage korduskatsed **[eksponentsiaalse taganemise](https://en.wikipedia.org/wiki/Exponential_backoff) ja värinaga**, et vältida sünkroonitud korduskatsete tormi, mis muudab lühikese tõrke enesetekitatud [teenusetõkestuseks](https://en.wikipedia.org/wiki/Denial-of-service_attack). Piirake korduskatsete arvu ja kogu ajaeelarvet, sest igavene kordamine lihtsalt liigutab riket. Ilma idempotentsuseta on korduskatsed ohtlikud. Ilma taganemiseta on korduskatsed hävitavad.

### Lisage kaskaadide peatamiseks kaitselülitid ja vaheseinad

**Kaitselüliti** jälgib sõltuvusele tehtavaid kutseid ja pärast rikete läve „avaneb“: ebaõnnestub jahtumisperioodi jooksul kiiresti, selle asemel et kuhjata vaevlevale teenusele rohkem päringuid, seejärel „avaneb pooleldi“, et taastumist testida. See peatab kaskaadi, kus aeglane allavoolu teenus ammendab iga kutsuja lõimed, kuni kogu süsteem seiskub. **Vaheseinad** (bulkheads) jaotavad ressursid (lõimekogumid, ühendusekogumid), nii et ühe sõltuvuse küllastumine ei saaks süüa teiste vajatavat mahtu. Siduge mõlemad graatsilise halvenemisega: kui mittekriitiline sõltuvus pole saadaval, tagastage vahemällu salvestatud või vaikevastused, mitte ärge laske kogu päringul ebaõnnestuda.

### Hallake hajutatud tehinguid saagadega, mitte kahefaasilise kinnitamisega

Tavaliselt ei saa hoida üht [ACID](https://en.wikipedia.org/wiki/ACID) (atomaarsus, järjepidevus, isoleeritus, püsivus) tehingut üle mitme teenuse või andmebaasi. Hajutatud [kahefaasiline kinnitamine](https://en.wikipedia.org/wiki/Two-phase_commit_protocol) on aeglane, lukustab ressursse ja vähendab kättesaadavust. Kasutage selle asemel **saaga mustrit**. Modelleerige äritehing kohalike tehingute jadana, millest igaüks avaldab järgmise käivitava sündmuse, koos **kompenseeriva tegevusega** iga sammu jaoks, mis võtab selle tagasi, kui hilisem samm ebaõnnestub. Saagasid on kahte liiki. **Koreograafia** puhul reageerivad teenused üksteise sündmustele ilma keskse juhtimiseta. **Orkestreerimise** puhul juhib keskne koordinaator samme, mille üle on lihtsam arutleda ja jälgida. Saagad võtavad omaks lõpliku järjepidevuse: süsteem läbib vahepealseid olekuid ja seejärel koondub. Seega kavandage kasutuskogemus ja auditirada arvestama olekutega „pooleli“ ja „kompenseeritud“.

### Käsitlege täpselt-üks-kord kui vähemalt-üks-kord pluss duplikaatide eemaldamine

[Sõnumivahendajad](https://en.wikipedia.org/wiki/Message_broker) ei saa tõrgete üle tõeliselt garanteerida täpselt-üks-kord edastamist. Mida nemad ja teie *saate* saavutada, on **vähemalt-üks-kord edastamine idempotentse töötlemisega**, mis annab täpselt-üks-kord *mõjud*. Kavandage tarbijad duplikaatsõnumeid turvaliselt käsitlema, kasutades idempotentsusvõtmeid või töödeldud sõnumite logi. Teadke täpselt oma vahendaja järjestuse ja edastamise garantiisid. Voogedastuseks kasutage teadlikult tarbijarühmi, partitsioone ja nihkehaldust ning tehke ümbertöötlemine turvaliseks, et saaksite voo pärast veaparandust taasesitada allavoolu olekut rikkumata.

### Instrumenteerige hajutatud vood otsast lõpuni

Võtke kasutusele jälgitavuse kolm sammast, korreleerituna üle teenusepiiride. Edastage **jälitus-/korrelatsiooni-ID** läbi iga hüppe, et saaksite järgida üht kasutaja päringut üle kõigi puudutatud teenuste (hajutatud jälitamine). Väljastage struktureeritud **mõõdikuid** (latentsuse protsentiilid, veamäärad, küllastumine, läbilaskevõime) teenuse ja sõltuvuse kaupa. Väljastage struktureeritud **logisid**, mis kannavad korrelatsiooni-ID-d. Kasutage seda kõike teenustaseme eesmärkide seadmiseks ja märguannete andmiseks sümptomite kohta, mida kasutajad tegelikult tunnevad, nagu veamäär ja latentsus, mitte ainult üksikute masinate tervise kohta. Hajussüsteemis pole jälgitavus valikuline tööriist. See on ainus viis mõista käitumist osalise tõrke korral.

## Kompromissid: plussid ja miinused

| Tehnika | Plussid | Miinused / kulu |
|---|---|---|
| Tugev järjepidevus | Lihtne vaimne mudel, aegunud lugemisi pole | Madalam kättesaadavus jaotuse ajal, suurem latentsus, koordineerimiskulu |
| Lõplik järjepidevus | Kõrge kättesaadavus, madal latentsus, skaleeritav | Aegunud lugemised, keeruline arutlus, vajab konfliktide lahendamist |
| Korduskatsed taganemisega | Üle elab mööduvad rikked automaatselt | Võimendab koormust väärkasutusel; vajab idempotentsust ja piire |
| Kaitselülitid / vaheseinad | Takistavad kaskaadrikkeid, ebaõnnestuvad kiiresti | Lisakeerukus, lävede häälestamine, enneaegse rakendumise risk |
| Saaga (vs 2PC) | Skaleeritav, kättesaadav, hajutatud lukke pole | Lõplik järjepidevus, kompensatsiooniloogika, raskem arutleda |

Peamine kompromiss on koordineerimise ja sõltumatuse vahel. Iga masinateülene garantii, mida soovite (järjepidevus, järjestus, täpselt-üks-kord), maksab latentsuse, kättesaadavuse või keerukuse. See nõuab, et masinad lepiksid kokku, ja kokkulepe ebausaldusväärse võrgu kaudu on kallis. Oskus on osta ainult äri tegelikult vajatavad garantiid, operatsiooni kaupa, ning kavandada kõik muu graatsiliseks halvenemiseks. Ostke järjepidevust üle ja süsteemid muutuvad aeglaseks ja hapraks. Ostke alla ja saate vaikse andmete rikkumise, mis ilmneb kuid hiljem auditi läbikukkumisena.

## Küsimused meeskonnaga arutamiseks

1. **Kas teie vastupidavusmustrid tarnitakse ühiste platvormi vaikeväärtustena või leiutab iga meeskond ajalõppe ja korduskatseid uuesti?** Peatükk käsitleb idempotentsust, ajalõppe, piiratud korduskatseid, kaitselüliteid ja jälitamist odavaimate ja töökindlaimatena, kui need ehitatakse korra ühisteekidesse ja platvormi vaikeväärtustesse. Suures organisatsioonis garanteerib igaühele käsitsi teostamise jätmine ebajärjekindluse: osa teid kordab mitteidempotentseid operatsioone, osal pole ajalõppu, osa ei väljasta korrelatsiooni-ID-d. Tooge tõend, auditeerides teenuste valimit ja loendades, mitu seab igale kaugkutsele selge ajalõpu ja edastab jälituse ID otsast lõpuni. Kui see arv on väike, on lahendus platvormiinvesteering, mitte koolitusmemo. Standardsed vaikeväärtused teevad vastupidavuse ka testitavaks ja auditeeritavaks, mida rahanduse ja riigisektori reguleerijad üha enam näidata ootavad.

2. **Kas ajalõpud ja korduskatsete eelarved komponeeruvad kogu kutseahelas või kordab sügav päring end katkestuseks?** Üks päring ületab sageli palju hüppeid ja kui iga kiht kordab sõltumatult kolm korda oma ajalõpuga, korrutub sisemine rike ja välimine kutsuja ootab kaugelt üle inimese taluvuspiiri. Määrake kasutajale suunatud päringule kogu ajaeelarve ja jagage see mööda ahelat alla, et sisemine teenus teaks, kui vähe aega on jäänud, ja ebaõnnestuks kiiresti, mitte ei korraks tormiks. Tooge sõltuvusgraaf ja päris jälg, liitke siis halvima juhu ajalõpu ja korduskatse kombinatsioon ning võrrelge sellega, mida kasutaja tegelikult ootab. Eksponentsiaalne taganemine värinaga ja katsete koguarvu piir hoiavad lühikese tõrke muutumast enesetekitatud teenusetõkestuseks. Sügavad lobisevad sünkroonahelad on siin vaenlane, nii et vastus võib suunata asünkroonsete voogude või vähemate hüpete poole.

3. **Millal te viimati süstisite rikkeid, mida kavand väidab üle elavat, ja mis läks katki, mida ei oodanud?** Vastupidavusmustrid on hüpoteesid, kuni teete süsteemi meelega rikki: tapate eksemplari, lisate sõltuvusele latentsust, kaotate osa sõnumeid, saadate partii kaks korda uuesti. Hajussüsteemis on huvitavad rikked osalised ja katkendlikud, nii et koodis õigena paistev kaitselüliti või saaga kompensatsioon võib tegeliku „aegus-aga-ehk-lõppes“ korral ikka valesti käituda. Tooge tegeliku harjutuspäeva või rikete süstimise tulemused, mitte kavandidokument, ning märkige, millised märguanded käivitusid, kui kaua võttis jälitamine rikke lokaliseerimine ja kas tekkis korduskatsete torm. Reguleeritud sektorites on rikke testimise tõend osa audiitoritele käitamisvastupidavuse näitamisest. Kui pole kunagi teinud, kuulub esimene katse testkeskkonda kitsa kahjustusulatuse ja katkestuslülitiga.

4. **Kas iga suure andmevoo puhul suudab omanikmeeskond nimetada pakutava järjepidevusmudeli ja kas see valik vastab äri tegelikule vajadusele?** CAP ja PACELC sunnivad operatsiooni kaupa teadlikku valikut, ometi on suures organisatsioonis vaikeväärtus triiv: voog, mis alustas lõpliku järjepidevusega madala panusega loenduri jaoks, taaskasutatakse millekski, mis nüüd kinnitab makseid või annab ligipääsu, ja keegi ei vaata garantiid uuesti. Vastukaalud on päris, sest tugev järjepidevus maksab jaotuse ajal kättesaadavuse ja latentsuse isegi ilma jaotuseta, lõplik järjepidevus aga ostab kiiruse aegunud lugemiste ja konfliktide lahendamise hinnaga, mille peate kavandama. Tooge peamiste andmevoogude kataloog, igaüks märgitud praeguse mudeli (tugev, põhjuslik, loe-oma-kirjutusi või lõplik) ja aegunud või kaotatud lugemise ärilise tagajärjega, ning otsige mittevastavusi, kus garantii on panustega võrreldes liiga tugev või nõrk. Suurettevõtte rahanduses ning riiklikes toetuste või identiteedisüsteemides on autoriteetse otsuse taga lõplikult järjepidev lugemine vaikne defekt, mis ilmneb kuid hiljem auditi leiu või ebaõige keeldumisena, nii et ülevaatus ise on tõend, mida audiitorid näha paluvad.

5. **Kuidas käituvad teie mitme teenuse äritehingud poolel teel ja kes vastutab nende lahtikeriv kompensatsioonide eest?** Kahefaasilise kinnitamise asendamine saagadega tähendab, et süsteem läbib nähtavaid vahepealseid olekuid ja samm võib õnnestuda, samas kui hilisem samm ebaõnnestub ja käivitab kompenseeriva tegevuse, mis selle pöörab. Suures meeskonnas tõstatab see raskeid omandiküsimusi: autoriseeri-debiteeri-krediteeri-pearaamat ahel ületab sageli mitut meeskonda ja kompensatsioon, mille üks meeskond unustab teostada, jätab raha või kirjed püsivalt vastuoluliseks. Kaaluge koreograafiat, kus teenused reageerivad üksteise sündmustele ilma keskse juhtimiseta ja voogu on raske näha, orkestreerimise vastu, kus koordinaator juhib ja jälgib samme komponendi käitamise hinnaga. Tooge tähtsaima saaga olekudiagramm, kompenseerivate tegevuste ja nende omanike nimekiri ning tõend, et olekuid „pooleli“ ja „kompenseeritud“ käsitletakse nii kasutuskogemuses kui ka auditirajas. Panganduses ja avaliku sektori juhtumihalduses ootavad reguleerijad, et rekonstrueeriksite täpselt, mis juhtus poolel teel ebaõnnestunud tehinguga, nii et modelleerimata vahepealne olek on vastavuslünk, mitte lihtsalt viga.

6. **Kas teie sõnumitarbijad elavad üle duplikaat- ja ümber järjestatud edastuse ning kas suudate seda tõestada, enne kui vahendaja küsimust sunnib?** Täpselt-üks-kord edastamine on müüt, seega päris garantii on vähemalt-üks-kord, ja tarbija, mis eeldab, et iga sõnum saabub üks kord ja järjekorras, töötleb topelt päeval, mil vahendaja pärast tõrkesiirdet partii uuesti edastab. Üle paljude meeskondade risk liitub, sest üks mitteidempotentne tarbija ühisel voos võib rikkuda allavoolu oleku, millest teised meeskonnad sõltuvad, ja rike on nähtamatu, kuni taasesitus või partitsioon sündmused ümber järjestab. Kompromiss on idempotentsusvõtmete, töödeldud sõnumite logi ning selge nihke- ja partitsioonihalduse inseneerikulu vaikse rikkumise kulu vastu. Tooge kriitiliste voogude tarbijate nimekiri, märkige, millised eemaldavad duplikaadid ja millised lihtsalt loodavad, ning tooge tegeliku taasedastuse või taasesituse testi tulemus, mitte kinnitus, et peaks korras olema. Riigiasutustevahelise andmevahetuse ja ettevõtte sündmustorude jaoks on võime voogu pärast veaparandust turvaliselt taasesitada, loomata duplikaatjuhtumeid või makseid, nii käitamisvajadus kui ka miski, mida audiitorid näha tahavad.

## Sektori vaade

**Idufirma.** Kahe-kolme liikuva osa ja platvormimeeskonnata pange vastu hajutatud masinavärgi ehitamisele, mida ei suuda mehitada. Ostke vastupidavus sealt, kus see elab SDK-s, mille makse- või sõnumipakkuja juba annab, ja kulutage napp tähelepanu kahele pöördumatut kahju ennetavale mustrile: idempotentsusvõti igal raha liigutaval või kontot muutval kutsel ning ajalõpp piiratud korduskatsega, et vilkuv ühendus ei teeks kunagi topelt. Hoidke võrguhüpete arv väike, sest iga lisatud sünkroonne sõltuvus on veel üks asi, mis võib ebaõnnestuda enne, kui kellelgi valves on seda märgata.

**Väikeettevõte.** Tõenäoliselt pole teil hajussüsteemide spetsialisti ja eelarve on kitsas, seega käsitlege seda ostmise-mitte-ehitamise küsimusena: eelistage hallatud järjekordi, hallatud andmebaase ja platvorme, mis käsitlevad teie eest korduskatseid, järjestust ja duplikaatide eemaldamist, taristule, mida peate ise käitama. Raamistage risk lihtsates terminites, teades, millised operatsioonid kahjustaksid klienti, kui need toimuksid kaks korda või tagastaksid aegunud andmeid, ja lülitage sisse tarnijate juba pakutavad idempotentsuse ja vähemalt-üks-kord funktsioonid. Vältige teenuste kokkuõmblemist ühise andmebaasi kaudu tehingu teesklemiseks, sest see taasloob vaikselt raskeima hajutatud probleemi ilma ühegi selle haldamise tööriistata.

**Suurettevõte.** Tuumprobleem on järjepidevus paljude meeskondade vahel, seega tarnige idempotentsus, ajalõpud, piiratud korduskatsed, kaitselülitid ja korreleeritud jälitamine ühiste platvormi vaikeväärtustena, mitte ärge laske igal rühmal neid käsitsi teha. Standardige, kuidas järjepidevusmudelid ja edastusgarantiid voo kaupa deklareeritakse, korraldage regulaarselt rikete süstimist ja harjutuspäevi ning tehke kogu ajaeelarved sügavates kutseahelates komponeeruvaks, et üks teenus ei saaks platvormi katkestuseks korrata. Juhtige vastupidavust mõõdetava võimekusena teenustaseme eesmärkidega kasutajale nähtavate sümptomite kohta, sest teie mahus võib üksainus puuduv ajalõpp kaskaadida pealkirjadesse jõudvaks katkestuseks.

**Riigisektor.** Asutustevahelised süsteemid tähendavad, et keegi ei oma tervikut, seega kavandage piiride jaoks, mida te ei kontrolli: püsivad järjekorrad vähemalt-üks-kord edastusega, duplikaatide eemaldamine stabiilse sõnumi-ID järgi ja korrelatsiooni-ID-d, mis voolavad üle asutuste joonte, et anda audiitoritele otsast lõpuni jälg. Hanke- ja läbipaistvusreeglid sunnivad dokumenteerima iga lõimingu järjepidevusmudeli ja edastusgarantii ning hoidma autoriteetsed otsused (identiteet, abikõlblikkus, toetus) tugevalt järjepidevatel lugemistel, mitte vahemällu salvestatud otspunktidel. Käsitlege testitud rikke tõendit ja rekonstrueeritavat tehinguajalugu tarnetulemustena, sest käitamisvastupidavus ja avalikkuse ees vastutus on lepingulised ja seadusest tulenevad kohustused, mitte sisemised viisakused.

## Näited

**Idufirma.** Väikesel finantstehnoloogia idufirmal on vaid kaks üle võrgu rääkivat liikuvat osa: rakendus ja kolmanda osapoole maksepakkuja. Isegi selles suuruses paneb see iga debiteerimispäringu kandma idempotentsusvõtit ja mähib kutse korduskatsesse taganemisega, nii et vilkuva ühenduse kadunud vastus ei debiteeri klienti kunagi topelt. Selle vahelejätmine tundub esimesel päeval odav, kuid esimene päris kasutajat tabav topeltmakse maksab toetuse tulekahju, tagasimakse ja mõlgi usalduses, mida noor ettevõte ei saa endale lubada.

**Suurettevõte.** Globaalne sõidujagamise platvorm töötleb reisimakseid saaga kaudu: autoriseeri kaart, debiteeri sõitja, krediteeri juht, salvesta pearaamatu kirje, igaüks kohalik tehing kompenseeriva pööramisega. Iga samm kannab idempotentsusvõtit, nii et võrgu ajalõpu järgsed korduskatsed ei debiteeri kunagi topelt. Pettuste skoorimise teenuse kutsed istuvad kaitselüliti taga; kui see tipptunnil halveneb, avaneb lüliti ja reisid lähevad konservatiivsele skoorile, selle asemel et blokeerida iga sõit. Kui klient vaidlustab reisi, laseb hajutatud jälitamine inseneridel seda sekunditega üle kümne teenuse järgida.

**Riigisektor.** Riiklikku identiteediteenust kasutavad kontrollimiseks paljud asutused. See pakub autoriteetseks olekukontrolliks tugevalt järjepidevat lugemist (toetust ei tohi kinnitada aegunud identiteedi andmete põhjal) ning suure mahuga mittekriitiliste päringute jaoks lõplikult järjepidevat vahemällu salvestatud otspunkti. Asutustevaheline andmevahetus käib üle püsiva sõnumijärjekorra vähemalt-üks-kord edastusega ning iga asutuse tarbija eemaldab duplikaadid sõnumi-ID järgi, nii et uuesti edastatud kirje ei loo topeltjuhtumit. Korrelatsiooni-ID-d voolavad üle asutuste piiride, andes audiitoritele otsast lõpuni jälje, kuidas kodaniku andmed liikusid osakondade vahel.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Hajussüsteemide distsipliin ostetakse odavalt ja selle puudumise eest makstakse katastroofiliselt. Kasutuselevõtu kulu on inseneride aeg idempotentsuse, ajalõppude, korduskatsete, kaitselülitite ja jälitamise ehitamiseks ühisteekidesse ja platvormi vaikeväärtustesse. See on tagasihoidlik, valdavalt ühekordne investeering, mis toob seejärel kasu igale meeskonnale. Kasutusele *võtmata* jätmise kulu mõõdetakse suurtes katkestustes: üksainus puuduv ajalõpp, mis kaskaadib platvormi täielikuks katkestuseks, mitteidempotentne maksetee, mis debiteerib tuhandeid kliente topelt, või saagata hajutatud tehing, mis jätab andmed püsivalt vastuoluliseks. Igaüks neist on pealkirjadesse jõudev intsident otsese tulu-, heastamis- ja mainekuluga ning reguleeritud sektorites trahvidega.

Esitage juhtkonnale argument kättesaadavuse ja kahjustusulatuse ümber. Vastupidavusmustrid vähendavad otseselt nii tõsiste intsidentide sagedust kui ka kestust, mõõdikuid, mida juhid juba tööaja ja keskmise taastumisajana jälgivad. Hajutatud jälgitavus on suurim üksikhoob MTTR-ile: korreleeritud jälitamisega meeskonnad lahendavad teenustevahelised intsidendid murdosa ajaga. Kuna neid võimekusi tarnitakse kõige paremini ühiste platvormi vaikeväärtustena, on nende meeskonnakohane lisakulu väike ja organisatsiooniülene tasu liitub. TCO argument on lihtne: vastupidavuse algusest sisseehitamine on murdosa selle tagantjärele lisamise kulust pärast katkestust, mis küsimuse sunnib.

## Antimustrid ja lõksud

- **Ajalõpud puuduvad.** Üksainus rippuv sõltuvus ammendab iga lõimu ja viib maha kogu süsteemi.
- **Mitteidempotentsete operatsioonide kordamine.** Topeltkõrvalmõjud: topeltmaksed, topeltkirjed, kahekordsed e-kirjad.
- **Korduskatsete tormid.** Sünkroonitud korduskatsed ilma taganemise ja värinata, mis võimendavad väikese tõrke katkestuseks.
- **Täpselt-üks-kord edastamise eeldamine.** Tarbijate ehitamine, mis lähevad katki duplikaatsõnumitel, mille vahendaja lõpuks ikka edastab.
- **Hajutatud tehingud ühise andmebaasi kaudu.** Teenuste sidumine ühe andmebaasi kaudu ACID-i teesklemiseks, taasluues hajutatud monoliidi.
- **Osalise tõrke eiramine.** Kood, mis eeldab, et kaugkutse kas õnnestub täielikult või ebaõnnestub täielikult, ilma „aegus, aga ehk lõppes“ käsitluseta.
- **Korrelatsiooni-ID-d puuduvad.** Teenustevahelise intsidendi silumine, otsides kümnes masinas seostamata logisid.
- **Lobisevad sünkroonsed kutseahelad.** Sügavad sünkroonsed sõltuvusgraafid, kus iga aeglane hüpe seiskab kogu päringu.

## Küpsusmudel

- **Tase 1: algatamine.** Kaugkutseid koheldakse nagu kohalikke kutseid. Ajalõpud puuduvad või on naiivsed, korduskatsed puuduvad või on hoolimatud ja rikked kaskaadivad üle süsteemi. Järjepidevuse ega edastuse kohta ühist vaadet pole ning teenustevahelise intsidendi silumine tähendab tagantjärele masinakaupa logide sorteerimist.
- **Tase 2: arendamine.** Mõned meeskonnad lisavad ajalõpud, baaskorduskatsed ja veidi idempotentsust, kuid praktikad on teenuste lõikes ebajärjekindlad. Logid on tsentraliseeritud, kuid korreleerimata, nii et päringu jälitamine üle hüpete on käsitsi. Hajutatud tehingute puhul loodetakse, et need toimivad, mitte ei modelleerita, ja järjepidevuse garantiid elavad üksikute inseneride peades.
- **Tase 3: standardimine.** Idempotentsus, piiratud korduskatsed, taganemine värinaga, kaitselülitid ja vaheseinad on ühisteekide kaudu organisatsiooniülene standard. Mitme teenuse tehinguid käsitlevad kompenseerivate tegevustega saagad, hajutatud jälitamine korrelatsiooni-ID-dega on paigas ning iga suur andmevoog dokumenteerib järjepidevusmudeli ja edastusgarantii. Reeglid on kirja pandud ja jõustatud kogu organisatsioonis, mitte jäetud igale meeskonnale.
- **Tase 4: juhtimine.** Vastupidavust mõõdetakse lähtetasemete suhtes, mitte ainult ei eksisteeri. Jälgitakse veamäära, latentsuse protsentiile, küllastumist ja läbilaskevõimet teenuse ja sõltuvuse kaupa, korduskatsete suhtarve ja kaitselüliti avanemise määra ning seatakse teenustaseme eesmärgid kasutajale nähtavate sümptomite kohta. Kontrollitakse, et kogu ajaeelarved komponeeruvad kutseahelates, teenustevaheliste intsidentide keskmine taastumisaeg on jälgitav mõõdik ning rikete süstimise ja harjutuspäevade tulemused toidavad numbreid, mis iga muudatust väravad.
- **Tase 5: orkestreerimine.** Vastupidavus on pidevalt parandatav platvormi vaikeväärtus, lõimitud kogu organisatsioonis ja tingimustele kohanev. Rikete süstimine käib rutiinselt tootmises kitsa kahjustusulatusega, süsteemid halvenevad kavandi järgi graatsiliselt ning järjepidevuse ja edastuse valikuid vaadatakse uuesti koormuse ja äripanuste nihkudes. Taseme 4 mõõdikud juhivad automaatseid vastuseid ja püsivat arhitektuurilist evolutsiooni, nii et hajutatud omand muutub iga intsidendiga vastupidavamaks, mitte lihtsalt ei ela seda üle.

## Arutelumõtted

1. Millised teie kriitilised operatsioonid on täna tõeliselt idempotentsed ja millised vaikselt ei ole?
2. Kas meeskond suudab iga suure andmevoo puhul järjepidevusmudeli ja edastusgarantii peast öelda?
3. Kus oleks kaitselüliti ära hoidnud viimase kaskaadkatkestuse?
4. Kui kaua võtab praegu üheainsa ebaõnnestuva päringu jälitamine üle kõigi puudutatud teenuste?
5. Millised teie „hajutatud tehingud“ toetuvad tegelikult õnnele ja millised on päris kompensatsioonidega saagad?
6. Kui sõnumivahendaja edastaks iga sõnumi tunni vältel kaks korda, mis läheks katki?

## Põhijäreldused

- Eeldage, et võrk on ebausaldusväärne ja rikked osalised; kavandage iga kaugsuhtlus aegluse, kadumise, dubleerimise ja ümberjärjestamise jaoks.
- Otsustage järjepidevus versus kättesaadavus operatsiooni kaupa CAP/PACELC abil; dokumenteerige iga voo pakutav mudel.
- Idempotentsus, ajalõpud, piiratud korduskatsed ja taganemine värinaga on üks pakett; ärge kunagi võtke korduskatseid kasutusele ilma teise kolmeta.
- Kaitselülitid ja vaheseinad ohjeldavad rikkeid; kompensatsioonidega saagad asendavad teostamatuid hajutatud tehinguid.
- Käsitlege edastust vähemalt-üks-kord kujul ja tehke töötlemine idempotentseks, et saavutada täpselt-üks-kord mõjud.
- Korreleeritud jälitamine, mõõdikud ja logid on ainus viis mõista ja käitada hajutatud vooge.

## Viited ja lisalugemine

- Martin Kleppmann, *Designing Data-Intensive Applications*
- Andrew Tanenbaum ja Maarten van Steen, *Distributed Systems: Principles and Paradigms*
- Michael Nygard, *Release It!: Design and Deploy Production-Ready Software*
- Sam Newman, *Building Microservices*
- Chris Richardson, *Microservices Patterns* (saagad, tehinguline sõnumside)
- Eric Brewer, „CAP Twelve Years Later“ ja Daniel Abadi PACELC-i kohta
- Leslie Lamport, „Time, Clocks, and the Ordering of Events in a Distributed System“
- Cindy Sridharan, *Distributed Systems Observability*
- Nassim Nicholas Talebi antihapruse mõiste (nagu seda rakendab vastupidavusinseneeria kirjandus)
