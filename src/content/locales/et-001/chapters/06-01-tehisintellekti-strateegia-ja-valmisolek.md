# 6.1 Tehisintellekti strateegia ja valmisolek

## Ülevaade ja motivatsioon

[Tehisintellekt](https://en.wikipedia.org/wiki/Artificial_intelligence) on teadusliku uudsuse seisundist muutunud põhivõimekuseks, mida suurtelt organisatsioonidelt oodatakse nüüd vastutustundlikult ja mastaabis rakendamist. Ettevõtete ja valitsusasutuste jaoks ei ole päris küsimus enam see, kas tehisintellekt suudab demos midagi muljetavaldavat teha. Küsimus on, kas konkreetne investeering lahendab päris probleemi paremini kui alternatiivid, kas seda saab aastaid ohutult käitada ning kas see elab üle auditi, hanke ja avaliku kontrolli. Tehisintellekti strateegia on distsipliin otsustada, kus tehisintellekti rakendada, kus seda vältida ning millised alused vajate, enne kui esimene mudel tootmisse jõuab.

Suurte meeskondade jaoks tõstavad mastaap ja inerts panuseid. Halvasti raamistatud algatus võib põletada eelarveid, tõmmata kõrvale andekaid insenere ja õõnestada usaldust reguleerijate ja kodanikega, kui see avalikult ebaõnnestub. Hästi valitud algatus võib automatiseerida rutiini, tuua esile sisenägemusi andmetest, milleni te varem ei jõudnud, ning vabastada oskuslikud inimesed kõrgema väärtusega tööks. Erinevus on harva mudel ise. See taandub sellele, kui hästi probleemi raamistate, kui valmis on teie andmed ja talendid ning kui aus on teie ärijuhtum.

Valitsuse ja reguleeritud kontekstid lisavad rohkem piiranguid. Avalik-õiguslikud asutused peavad põhjendama kulutusi, tagama läbipaistvuse, vältima ebaseaduslikku diskrimineerimist ja jääma vastutavaks valitud ametnike ja avalikkuse ees. Hankereeglid võivad keelata ühe tarnija lukustuse, nõuda selgitatavust ja nõuda, et tarnijad avaldaksid mudeli käitumise. Siin käsitlege vastavust, auditeeritavust ja väljumisvõimalusi esmajärgu nõuetena, mitte järelmõtetena.

## Põhiprintsiibid

- Alustage probleemist, mida tasub lahendada, mitte tehnoloogiast, mis otsib kasutust.
- Eelistage lihtsaimat lähenemist, mis vajaduse täidab; tehisintellekt on üks valik paljude seas ja sageli mitte parim.
- Käsitlege andmete valmisolekut, talente ja platvormi küpsust eeltingimustena, mitte paralleelsete tööjadadena, mille hiljem korda teete.
- Tehke ehita-versus-osta otsused selgesõnaliselt ja vaadake need üle, kui turg ja teie võimekused muutuvad.
- Kvantifitseerige omamise kogukulu, sealhulgas käitamine, jälgimine ja lõpuks asendamine, mitte ainult litsents või pilootprojekt.
- Kavandage väljumist esimesest päevast: vältige arhitektuure, mis teevad tarnija või mudeli vahetamise ülemääraselt kalliks.
- Reguleeritud ja avalikes keskkondades käsitlege läbipaistvust, hankevastavust ja vastutust kavandipiirangutena.
- Mõõtke tegutsemata jätmise kulu tegutsemise kulu kõrval.

## Soovitused

### Raamistage probleem enne tehnoloogia valimist

Kirjutage ühelehekülje probleemipüstitus. Nimetage otsus või ülesanne, mida soovite parandada, praegune lähtetase, mõõdetav tulemus, mida soovite, ja mis juhtub, kui süsteem eksib. Seejärel küsige, kas probleem sobib tehisintellektile üldse. Kas on piisavalt asjakohaseid andmeid? Kas ülesanne on mustripõhine, mitte reeglipõhine? Kas saate taluda tõenäosuslikke vastuseid? Kas inimene saab väljundit kontrollida? Paljud probleemid lahendatakse paremini deterministliku tarkvara, parema protsessikavandi või lihtsalt parema andmehügieeniga. Kirjutage selgesõnaliselt üles, kus tehisintellekt *ei* sobi: näiteks otsused, mis peavad seaduse järgi olema täiesti selgitatavad, või kus haruldase vea hind on katastroofiline ja tabamatu.

### Kasutage otsustuspuud ehita-versus-osta-versus-peenhäälesta-versus-viipa

Liikuge odavaimalt ja kiiremalt kõige kallimani ja kontrollitumani:

1. **Viipake olemasolevat majutatud mudelit.** Kui üldotstarbeline mudel (näiteks Anthropicu Claude või teiste pakkujate võrreldavad pakkumised) lahendab probleemi hoolika viipamise ja otsinguga, tehke seda esmalt. Madalaim kulu, kiireim iteratsioon, treeningutaristut pole.
2. **Täiendage otsingu või tööriistadega.** Kui lünk on teadmistes või tegevustes, lisage [otsinguga täiendatud genereerimine](https://en.wikipedia.org/wiki/Retrieval-augmented_generation) (RAG), mis toob päringu ajal asjakohased dokumendid ja annab need mudelile kontekstina, ning tööriistakasutus, enne kui puudutate mudeli kaalusid.
3. **Peenhäälestage või kohandage.** Kui viipamine ei suuda järjepidevalt saavutada vajalikku täpsust, tooni või vormingut, [peenhäälestage](https://en.wikipedia.org/wiki/Fine-tuning_(deep_learning)) väiksemat mudelit oma andmetel: see tähendab eeltreenitud mudeli edasitreenimist teie näidetel, et seda spetsialiseerida. See ostab kontrolli [MLOps](https://en.wikipedia.org/wiki/MLOps)'i (masinõppe operatsioonide) torustiku hinnaga.
4. **Ostke spetsialiseeritud toode.** Hästi määratletud valdkondade (dokumenditöötlus, pettuseskoorimine) jaoks võib küps tarnija toode ületada kõike, mida ehitate.
5. **Ehitage nullist.** Jätke [alusmudelite](https://en.wikipedia.org/wiki/Foundation_model) (laiadel andmetel eeltreenitud suured mudelid, mis kohanduvad paljude ülesannetega) treenimine organisatsioonidele, kellel on ainulaadsed andmed, sügavad talendid ja strateegilised põhjused. Peaaegu kõigi ettevõtete ja asutuste jaoks on see vale valik.

### Looge andmete, talentide ja platvormi eeltingimused

Auditeerige oma andmeid kättesaadavuse, kvaliteedi, märgendamise, päritolu ja kasutamise õigusliku aluse osas. Kinnitage, et teil on tegelikult õigus neid tehisintellekti jaoks kasutada, sealhulgas mis tahes isiku- või kolmanda osapoole andmeid. Hinnake talente ausalt: vajate andmeteadlasi ning ka masinõppeinsenere, andmeinsenere, tootejuhte, kes mõistavad tõenäosuslikke süsteeme, ja ülevaatajaid, kes suudavad väljundeid hinnata. Enne skaleerimist looge platvormi lähtetase: eksperimentide jälgimine, mudeliregister (treenitud mudeliversioonide ja nende kinnitusseisundi kirjete süsteem), jälgimine ja turvaline teenindamine, nii et iga uus kasutusjuhtum ei leiutaks operatsioone uuesti.

### Käsitlege reguleeritud ja valitsuse kontekste tahtlikult

Tooge hanke-, õigus- ja riskimeeskonnad vara kaasa. Nõudke tarnijatelt mudeli päritolu, treeningandmete praktikate, hindamistulemuste ja teadaolevate piirangute avalikustamist. Eelistage lepinguid, mis annavad teie andmete ja viipade teisaldatavuse, ning vältige varalisi vorminguid, mis teid lõksu püüavad. Kus sobiv, avaldage avalikkusele suunatud tehisintellektisüsteemide eesmärk ja kaitsemeetmed ning andke inimestele kanal automatiseeritud otsuste vaidlustamiseks. Joondage tunnustatud raamistikega (vt peatükk 6.5), et auditid leiaksid dokumenteeritud, kaitstava protsessi.

### Arvutage omamise kogukulu ja kaitske end lukustuse vastu

Modelleerige kogu elutsükli kulu: järeldamine või litsentsimine, andmetorustikud, inimülevaatus, jälgimine, ümbertreenimine, intsidentidele reageerimine ja kasutuselt kõrvaldamine. Võrrelge seda status quo ja alternatiivide kuluga. Vähendage lukustust, pannes mudeli sisemise liidese taha, hoides viiped ja hindamisandmekogumid teisaldatavatena ning testides aeg-ajalt teist pakkujat.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused | Parim, kui |
|---|---|---|---|
| Viipamine majutatud mudelile | Kiire, odav, taristut pole, lihtne vahetada | Vähem kontrolli, kulu kutse kohta, andmete jagamise küsimused | Prototüübid, laiad ülesanded, ebakindlad nõuded |
| Otsinguga täiendamine | Põhjendab vastused teie andmetes, uuendatav | Otsingu kvaliteet on raske, lisab taristut | Teadmistemahukad ülesanded |
| Väiksema mudeli peenhäälestamine | Kontroll, madalam kulu kutse kohta mastaabis, kohapealne võimalus | Vajab MLOps'i, andmeid ja hooldust | Stabiilsed, suure mahuga, spetsialiseeritud ülesanded |
| Toote ostmine | Tõestatud, toetatud, kiire väärtuseni | Litsentsikulu, lukustus, piiratud sobivus | Hästi määratletud tavaprobleemid |
| Alusmudeli ehitamine | Maksimaalne kontroll ja eristumine | Tohutu kulu, haruldased talendid, kõrge risk | Peaaegu iial, väljaspool piirilaboreid |

Domineeriv kompromiss on kontroll versus kulu ja kiirus. Viipamine annab teile kõige rohkem kiirust ja paindlikkust, kuid kõige vähem kontrolli; ehitamine annab kõige rohkem kontrolli, kuid nõuab ressursse, mida vähesed organisatsioonid peaksid kulutama. Enamik suuri meeskondi peaks elama keskel: esmalt viipama ja otsima, peenhäälestama valikuliselt ja ostma tavavajaduste jaoks. Lukustus vahetab lühiajalise mugavuse pikaajalise riski vastu ja see loeb eriti valitsuses, kus mitmeaastased väljumiskohustused on tavalised.

## Küsimused meeskonnaga arutamiseks

1. **Kus asub iga meie kolmest peamisest kandidaatkasutusjuhust viipa-siis-otsi-siis-peenhäälesta-siis-osta-siis-ehita redelil ja milline tõend liigutaks seda ühe pulga võrra?** See loeb, sest enamik raisatud tehisintellekti kulutustest tuleb liiga kõrge pulga pealt alustamisest: mudeli treenimine, kui hoolikas viipamine oleks töötanud. Suure meeskonna jaoks hoiab redeli kokkuleppimine jagatud vaikeväärtusena ära iga rühma kalli torustiku uuesti leiutamise. Tooge iga kandidaadi ühelehekülje probleemipüstitus, praegune lähtetase ja aus lugemine, kas lünk on teadmistes (otsing), järjepidevuses (peenhäälestamine) või lahendatud tavaasjas (osta). Ettevõtte ja valitsuse keskkondades lisage iga pulga hanke- ja auditikulu, sest peenhäälestatud mudel tõmbab kaasa MLOps'i koormuse, mida majutatud kutse ei tee. Vastus peaks laskma teil ruumis vähemalt ühe üleulatuvalt piiritletud projekti tappa või alandada.

2. **Milline on meie konkreetne väljumisplaan tarnija või mudeli jaoks, millest kõige rohkem sõltume, ja kas oleme seda tegelikult testinud?** Lukustust on odav vastu võtta ja kallis lahti harutada ning valitsuses võite kanda mitmeaastaseid väljumiskohustusi, mida te ei suuda täita, kui te iial harjutanud pole. Tooge nimekiri varalistest funktsioonidest, millele toetute, kas viiped ja hindamisandmekogumid on teisaldatavad ning kuidas mudel asub sisemise liidese taga (või ei asu). Signaal, mida jälgida, on, kas keegi on kunagi käitanud teie hindamiskomplekti teise pakkuja vastu; kui ei, on teie väljumisplaan lootus, mitte plaan. Kui aus vastus on, et vahetamine võtaks kuid ja nõuaks põhikoodi ümberkirjutamist, käsitlege seda kavandidefektina, mis tuleb praegu parandada, mitte sillana, mida hiljem ületada.

3. **Mida ütleb aus valmisoleku tulemuskaart meie andmeõiguste kohta ja milliseid kasutusjuhte see täna diskvalifitseerib?** Andmete valmisoleku vahelejätmine on rike, mis uputab pilootprojektid vaikselt: mudel töötab, kuid teil polnud iial õiguslikku alust andmeid kasutada või need on märgendamata ja päritolu jälgimata. Suure organisatsiooni jaoks tõstavad isiku- ja kolmanda osapoole andmed nõusoleku ja lepingulisi piiranguid, mis varieeruvad jurisdiktsiooni ja andmekogumi järgi. Tooge iga kandidaadi kättesaadavuse, kvaliteedi, märgendamise, päritolu ja õigusliku aluse audit ning olge valmis märkima mõned kasutusjuhud blokeerituks, kuni andmete alused on olemas. Reguleeritud ja avalikes keskkondades ei ole kasutamatu õiguslik alus viivitus, vaid kõva peatus ja valmisolekutöö rahastamine peaks olema plaanis selgesõnaline rida, mitte järelmõte.

4. **Kuidas me teame, et elav tehisintellekti kasutusjuhtum tegelikult töötab, ja milline tõend paneks meid selle tapma?** Enamik tehisintellekti portfelle kogub zombisid: pilootprojekte, mis tarniti, tegid kellelegi mulje ja jooksevad nüüd igavesti, ilma et keegi kontrolliks, kas need veel oma kulu teenivad. Leppige kokku lähtetase ja edumõõdik enne käivitamist, seejärel seadke selgesõnaline tapmislävi, nii et otsus lõpetada tehakse ette, mitte ei kaitsta hetkes. Tooge praegune mõõdik, inimjärelevalve kulu tulemuse kohta ja triiv, mida olete pärast käivitamist näinud. Ettevõtte ja valitsuse portfellide jaoks nimetage, kes vaatab iga süsteemi üle kindla rütmiga ja kellel on volitus see pensionile saata; kasutusjuhtum, mille ülevaatamise eest keegi ei vastuta, on see, mida keegi iial välja ei lülita.

5. **Kus inimene jääb tsüklisse, mis see järelevalve maksab ja kas oleme seda tegelikult eelarvestanud?** Odavaima väljanägemisega tehisintellekti kasutusjuhud on need, mis vaikselt eeldavad täisautomatiseerimist, siis lekitavad kulu ülevaatuse, parandamise ja eskalatsiooni kaudu, mida tegelikkus tagasi sunnib. Otsustage tahtlikult, millised otsused peab inimene kinnitama, millised võib mudel üksi teha ja millised ei tohi kunagi, siis hinnake sellest tulenev inimaeg. Tooge madala kindlusega juhtumite maht, vale vastuse hind ja praegune eskalatsiooniteek. Reguleeritud ja avalikes keskkondades siduge iga automatiseeritud otsus vastutava ametniku ja edasikaebuse teega, sest järelevalve, mida te kirjeldada ei suuda, on järelevalve, mida teil ei ole.

6. **Kas meil on talendid ja platvorm, et käitada seda, mida pakume, või eeldame vaikselt võimekust, mida meil pole?** Ambitsioonikad tehisintellekti plaanid ebaõnnestuvad vähem mudeli kui glamuurita aluste tõttu: pole kedagi torustikku hooldama, pole kedagi, kes suudaks väljundeid hinnata, pole platvormi, kuhu juurutada. Sobitage iga kandidaatkasutusjuht oskuste ja taristuga, mida see tegelikult vajab, ning olge aus, kus lünk on töölevõtt, partner või põhjus mitte ehitada. Tooge inventuur, kes saab iga süsteemi tootmises omada, millisel platvormil see jookseb ja milliseid võimekusi peaksite ostma. Suure või avaliku organisatsiooni jaoks lisage hanke- ja töölevõtu ooteajad, sest plaan, mis sõltub talentidest, mida te asjakohase akna jooksul värvata ei suuda, on plaan alatäita.

## Sektori vaade

**Idufirma.** Kiirus ja ellujäämine domineerivad. Valige üks kitsas kasutusjuht, mis puudutab teie põhiväärtust, tarnige see majutatud mudelil õhukese liidese taga ja piirake kulutusi rangelt. Vältige taristu ehitamist või mudelite treenimist: teie nappim ressurss on inseneeriatähelepanu ja peenhäälestatud torustik, mida te hooldada ei suuda, on kohustus, mitte vallikraav. Hoidke vahetamine odavana, et saaksite jälgida kiiresti liikuvat turgu.

**Väikeettevõte.** Teil tõenäoliselt pole andmeteadlasi ja eelarve on kitsas, seega käsitlege tehisintellekti kui midagi, mida ostate juba kasutatavatesse tööriistadesse manustatuna, mitte programmina, mida mehitate. Raamistage valmisolek andmehügieeni ja privaatsuse küsimusena, mitte masinõppeprojektina: teadke, milliseid kliendiandmeid hoiate, mida tohite nendega teha ja kus vale automatiseeritud vastus maksaks teile kliendi. Eelistage tarnijaid, kes teevad tehisintellekti valikuliseks, läbipaistvaks ja lihtsalt välja lülitatavaks.

**Suurettevõte.** Probleem on portfelli valitsemine üle paljude meeskondade: jagatud ehita-versus-osta redel, järjepidevad valmisoleku hindamised ning lukustuse ja kogukulu analüüs, et rühmad lõpetaksid kalli torustiku uuesti leiutamise. Eelarvestage MLOps'i ja inimjärelevalve koormus selgesõnaliselt, standardiseerige liidesekiht, et pakkujad püsiksid vahetatavad, ning hallake tehisintellekti kasutusjuhte portfellina selgete mõõdikute ja tapmiskriteeriumidega, mitte pilootprojektide hajutusena.

**Riigisektor.** Läbipaistvus, hankereeglid ja vastutus kujundavad iga valiku. Eelistage süsteeme, mis tsiteerivad ametlikke allikaid, mitte ei genereeri poliitikat, hoidke inimene vastutavana tagajärgedega otsuste eest ning nõudke lepingutes andmete teisaldatavust ja mudeli piirangute avalikustamist. Avaldage lihtkeelne kirjeldus ja edasikaebuse tee, austage mis tahes mitmeaastaseid väljumiskohustusi, mille allkirjastate, ning hoidke tehisintellekt eemal lõplikest hindamisotsustest, mis peavad toetuma vastutavale ametnikule.

## Näited

**Idufirma.** Viie inimesega ajaplaneerimise idufirma tahtis lisada loomuliku keele funktsiooni „broneeri mulle kohtumine“, tõmbamata oma kahte inseneri põhitootelt. See valis väikseima probleemi, mis loeb, päringu parsimise pakutud ajaks, ja tarnis selle majutatud mudeliga õhukese sisemise API taga, et saaks hiljem pakkujat vahetada. Meeskond seadis kõva kuise kulutuse ülempiiri, jälgis, kas kasutajad nõustuvad pakutud aegadega, ja leppis kokku, et vaatab peenhäälestatud mudeli uuesti üle ainult siis, kui maht kunagi lisatööd õigustaks.

**Suurettevõte.** Rahvusvaheline kindlustaja tahtis kiirendada nõuete sorteerimist. Kohandatud mudeli treenimise asemel raamistas see probleemi kitsalt (suunata ja kokku võtta sissetulevad nõuded), prototüüpis majutatud mudeliga pluss otsing üle poliisidokumentide ning mõõtis inimese käsitlusaja ja täpsuse vastu. Alles pärast väärtuse tõestamist peenhäälestas see väiksema mudeli kõige suurema mahuga nõudetüübi jaoks, et vähendada kutse kulu. See hoidis mudeli sisemise API taga, et saaks pakkujaid vahetada, ja modelleeris kolmeaastase kogukulu, mis hõlmas madala kindlusega juhtumite inimülevaatust.

**Riigisektor.** Riiklik maksuamet kaalus tehisintellekti assistenti, et aidata töötajatel vastata kodanike päringutele. Kuna need vastused puudutasid õiguslikke kohustusi, nõudis amet läbipaistvust: süsteem võis tuua esile ainult ametlikke juhiseid tsitaatidega, iial leiutada poliitikat, ja inimene vaatas iga automatiseeritud soovituse üle enne selle väljasaatmist. Hange nõudis, et tarnija avalikustaks mudeli piirangud ja annaks andmete teisaldatavuse, ning amet avaldas süsteemi lihtkeelse kirjelduse ja edasikaebuse tee. See hoidis tehisintellekti lõplikest hindamisotsustest täielikult eemal, jättes need vastutavatele ametnikele.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Tehisintellekti strateegia on olemas, et aidata teil vältida kahte peegelpidist ebaõnnestumist: üleinvesteerimist tehisintellekti, mis iial ei tasu ära, ja alainvesteerimist, kui konkurendid või kaasasutused eest ära tõmbavad. ROI tuleb säästetud tööjõust, lühenenud tsükliajast, vähenenud veamääradest ja võimaldatud uutest võimekustest. Mõõtke neid tegeliku lähtetaseme vastu ja diskonteerige inimjärelevalve päris kulu, mis harva kaob.

Omamise kogukulu peab sisaldama glamuurita rea-üksusi: andmetorustikud, jälgimine, ümbertreenimine, kui maailm triivib, turbeülevaatus ja lõpuks kasutuselt kõrvaldamine. Pilootprojekt, mis tundub odav, võib muutuda kalliks, kui see jookseb aastaid mastaabis. Esitage ka mitte-omaksvõtmise kulu: aeglasem teenus, kõrgem käsitsi kulu ja strateegiline triiv. Esitage juhtkonnale juhtum portfelli vaatega: mõned kõrge kindlusega panused, selged edumõõdikud, tapmiskriteeriumid ebaõnnestumiste jaoks ja valmisoleku hinnang, mis näitab, et andmete ja talentide alused on olemas. Paluge juhtidel valmisolek selgesõnaliselt rahastada; jätke see vahele ja garanteerite kalli ümbertöö.

## Antimustrid ja lõksud

- **Lahendus, mis otsib probleemi.** Tehisintellekti ostmine, sest kaaslased tegid, siis kasutusjuhu jahtimine.
- **Andmete valmisoleku vahelejätmine.** Mudelite käivitamine andmetel, mis on kättesaamatud, märgendamata või õiguslikult kasutamatud.
- **Demopõhised otsused.** Pühendumine lihvitud demo põhjal ilma tootmiskvaliteediga hindamiseta.
- **Inimtsükli eiramine.** Täisautomatiseerimise eeldamine ja ülevaatuse alaeelarvestamine, mis on koht, kus enamik kulu peidab.
- **Vaikne lukustus.** Sügav ehitamine ühe tarnija varalistele funktsioonidele ilma väljumisplaanita.
- **Operatsioonide alahindamine.** Juurutamise käsitlemine finišina, mitte hooldusekohustuse algusena.
- **Vastavus järelmõttena.** Läbipaistvuse ja auditeeritavuse tagantjärele paigaldamine pärast kavandamist, kulu kordsetel.

## Küpsusmudel

1. **Algatamine.** Ad hoc eksperimendid, jagatud strateegiat pole, otsuseid juhivad hype ja üksikisikute entusiasm.
2. **Arendamine.** Probleemi raamistamine eksisteerib mõne projekti jaoks; ilmub esimene platvormi lähtetase; ehita-versus-osta on arutatud, kuid ebajärjekindel.
3. **Standardimine.** Tehisintellekti kasutusjuhtude portfell selgete mõõdikutega, dokumenteeritud otsustuspuu, valmisoleku hindamised ning lukustuse ja kogukulu analüüs, rakendatud järjepidevalt üle meeskondade.
4. **Juhtimine.** Portfelli mõõdetakse: valmisolekut, ROI-d, kogukulu ja inimjärelevalve kulu jälgitakse lähtetasemete vastu; tapmiskriteeriume jõustatakse tõendite alusel; tarne- ja kvaliteedimõju juhivad iga jätka-või-peata otsust.
5. **Orkestreerimine.** Tehisintellekti strateegia on integreeritud äri- ja riskiplaneerimisega; valmisolekut hoitakse pidevalt; organisatsioon pensionib, asendab ja piiritleb rutiinselt ümber tehisintellektisüsteeme tõendite põhjal, tasakaalustades portfelli ümber, kui turg ja riskipilt nihkuvad.

## Arutelumõtted

- Kuidas otsustada, millal probleem on tehisintellektile tõeliselt sobimatu, ja kellel on volitus ei öelda?
- Milline valmisoleku lävi peaks värava taga hoidma projekti pilootprojektist tootmiseni?
- Kui palju lukustust on vastuvõetav vastutasuks kiirema väärtuseni jõudmise eest?
- Kuidas peaksid läbipaistvuskohustused valitsuses kujundama ehita-versus-osta valikut?
- Kuidas hoida kogukulu hinnanguid ausana, kui tarnijatel ja entusiastidel on stiimulid neid alahinnata?
- Kes omab tehisintellekti portfelli ja kuidas tapmisotsuseid tehakse?

## Põhijäreldused

- Strateegia algab päris probleemist ja ausast lähtetasemest, mitte tehnoloogiast.
- Eelistage lihtsaimat valikut: viipa, siis otsi, siis peenhäälesta, siis osta ja harva ehita nullist.
- Andmete, talentide ja platvormi valmisolek on eeltingimused; nende rahastamine on osa plaanist.
- Reguleeritud ja valitsuse kontekstid nõuavad läbipaistvust, hankevastavust ja väljumisvõimalusi kavandi järgi.
- Modelleerige täielik kogukulu ja tegevusetuse kulu ning kaitske end tarnija lukustuse vastu esimesest arhitektuuriotsusest alates.

## Viited ja lisalugemine

- Ajay Agrawal, Joshua Gans ja Avi Goldfarb, *Prediction Machines: The Simple Economics of Artificial Intelligence*.
- Eric Siegel, *The AI Playbook: Mastering the Rare Art of Machine Learning Deployment*.
- Andriy Burkov, *The Hundred-Page Machine Learning Book*.
- National Institute of Standards and Technology, *AI Risk Management Framework (AI RMF 1.0)*.
- Organisation for Economic Co-operation and Development, *OECD AI Principles*.
- Thomas H. Davenport, *The AI Advantage: How to Put the Artificial Intelligence Revolution to Work*.
