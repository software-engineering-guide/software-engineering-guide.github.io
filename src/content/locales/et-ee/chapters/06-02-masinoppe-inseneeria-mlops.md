# 6.2 Masinõppe inseneeria (MLOps)

## Ülevaade ja motivatsioon

Masinõppe inseneeria, mida tavaliselt nimetatakse [MLOps'iks](https://en.wikipedia.org/wiki/MLOps), on distsipliin, mis viib [masinõppe](https://en.wikipedia.org/wiki/Machine_learning) märkmikest ja eksperimentidest välja töökindlatesse, jälgitavatesse, hooldatavatesse tootmissüsteemidesse. Traditsiooniline tarkvara käitub nii, nagu selle kood ütleb. Masinõppesüsteem käitub nii, nagu ütlevad üheskoos selle kood, selle andmed ja selle õpitud mudeli parameetrid. See muudab masinõppesüsteemid raskemini testitavaks, raskemini reprodutseeritavaks ja kalduvaks vaikselt ebaõnnestuma, kui maailm triivib andmetest eemale, millel need treeniti. MLOps toob tarkvarainseneeria rangust (versioonihaldus, testimine, pidev tarne ja jälgimine) sellesse koodi pluss andmed pluss mudelid kolmeosalisse tegelikkusse.

Suurte meeskondade jaoks on MLOps see, mis eraldab ühekordse mudeli, mis demos hiilgab, mudelite parvest, mida paljud meeskonnad saavad ehitada, juurutada ja ohutult käitada. Ilma jagatud platvormide ja praktikateta leiutab iga meeskond andmetorustikud, treeningutsüklid ja juurutuse uuesti ning lõpetate habraste süsteemidega, mida keegi ei saa kuus kuud hiljem reprodutseerida. Ettevõtted toetuvad MLOps'ile, et skaleerida kümnete mudeliteni, täita teenusetaseme eesmärke ja rahuldada audiitoreid, kes küsivad, kuidas antud ennustus saadi.

Valitsuses ja reguleeritud tööstustes on MLOps sageli maskeeritud vastavusnõue. Reprodutseeritavus, päritolu ja versioonimine on see, mis lubab asutusel vastata õiguslikult olulisele küsimusele: milline täpselt mudel, treenitud millistel andmetel, millise koodiga, tegi otsuse, mis mõjutas kodanikku? Küps MLOps-praktika hoiab selle küsimuse vastatavana aastaid hiljem, mis on nii hea inseneeria kui ka õiguslik kaitsemeede.

*Vt ka:* peatükk 8.1 (CI/CD ja tarne), peatükk 9.2 (jälgitavus ja seire) ja peatükk 6.6 (tehisintellekti infrastruktuur ja operatsioonid).

## Põhiprintsiibid

- Käsitlege andmeid, koodi ja mudeleid ühiselt versioonitud artefaktidena; mis tahes ühe muutmine muudab süsteemi käitumist.
- Automatiseerige tee andmetest treenitud mudelini ja juurutuseni, et see oleks korratav ja auditeeritav.
- Tehke iga mudel jälgitavaks täpsete andmete, koodi ja konfiguratsioonini, mis selle tootsid.
- Hinnake mudeleid representatiivsetel, kõrvale jäetud andmetel enne juurutamist ja jätkake hindamist pärast.
- Eeldage, et mudelid halvenevad; jälgige triivi (reaalajaliste andmete või sisend-väljund seoste järkjärgulist lahknemist sellest, millel mudel treeniti), andmekvaliteedi probleeme ja jõudluse kadu esimesest päevast.
- Eelistage igavaid reprodutseeritavaid torustikke nutikatele reprodutseerimatutele eksperimentidele.
- Eraldage eksperimenteerimiskiiruse ja tootmise töökindluse mured ning ühendage need tahtlikult.

## Soovitused

### Hallake kogu masinõppe elutsüklit selgesõnaliselt

Määratlege ja instrumenteerige iga etapp: andmete vastuvõtt ja valideerimine, [tunnuste inseneeria](https://en.wikipedia.org/wiki/Feature_engineering), treenimine, hindamine, juurutamine ja jälgimine. Tehke etappide piirid selgesõnaliseks, et iga ühte saaks testida, korrata ja auditeerida. Vältige tavalist rikkemustrit, kus mudel treenitakse ad hoc märkmikus ja visatakse üle aia operatsioonidele. Selle asemel mähkige elutsükkel orkestreeritud torustikku, mida iga volitatud insener saab puhtalt väljavõetud koopialt käitada.

### Kasutage tunnuste hoidlaid, eksperimentide jälgimist ja mudeliregistreid

**Tunnuste hoidla** tsentraliseerib tunnuste definitsioonid, nii et samu teisendusi käitatakse nii treeningus kui teenindamises. See kõrvaldab treening-teenindus-kallutatuse (ebajärjekindlused selles, kuidas tunnuseid arvutatakse treeninguks versus reaalajas ennustusteks) ja laseb meeskondadel tunnuseid taaskasutada, mitte neid uuesti arvutada. **Eksperimentide jälgimine** registreerib iga treeningukäigu parameetrid, koodiversiooni, andmeversiooni ja mõõdikud, nii et tulemused on võrreldavad ja reprodutseeritavad. **Mudeliregister** on treenitud mudelite kirjete süsteem, mis hoiab versioone, päritolu, hindamistulemusi, kinnitusseisundit ja juurutusetappi. Üheskoos lasevad need teil vastata küsimusele „mis muutus?“, kui käitumine nihkub, ning edutada või tagasi pöörata mudeleid valitsetud etappide kaudu.

### Tehke andmed ja mudelid reprodutseeritavaks ja versioonituks päritoluga

Versioonige oma andmekogumeid, mitte ainult koodi. Kasutage sisu järgi adresseeritavat salvestust või andmeversioonimise tööriistu, et treeningukäik viitaks muutumatule hetktõmmisele. Kinnitage kood git-commitidega ning keskkonnad lukustatud sõltuvuste ja konteineripiltidega. Jäädvustage päritolu otsast lõpuni: millised toorandmed toitsid milliseid tunnuseid, millised tunnused ja kood tootsid millise mudeli ning kus see mudel on juurutatud. Kui tabab intsident või audit, muudab päritolu kohtuekspertiisi õudusunenäo lihtsaks päringuks. Salvestage juhuslikkus (seemned) ja riistvara kus iganes tulemused neist sõltuvad.

### Valige juurutusmustrid, mis sobivad töökoormusega

- **Partii** hindamine jookseb ajakava järgi suurte andmekogumite üle; lihtsaim käitada, viivituse suhtes tolerantne, ideaalne aruannete ja perioodiliste otsuste jaoks.
- **Veebipõhine (reaalajas)** teenindamine vastab üksikutele päringutele kitsastes viivituseelarvetes; vajab madala viivitusega tunnuste otsingut ja hoolikat mahuplaneerimist.
- **Voogedastus** hindab sündmusi pidevalt, kui need saabuvad; sobib pettuse tuvastamiseks ja jälgimiseks, kus värskus on kriitiline.
- **Äär** käitab mudeleid seadmetel või kohapealsel riistvaral viivituse, privaatsuse, ühenduvuse või andmesuveräänsuse põhjustel, tavaline valitsuses ja välitingimustes.

Valige lihtsaim muster, mis nõude täidab, ja kavandage oma väljarullimine varjujuurutuste, kanaarilindude ja kohese tagasipööramisega.

### Jälgige triivi, halvenemist ja andmekvaliteeti

Instrumenteerige sisendeid ja väljundeid tootmises. Jälgige **andmetriivi** (sisendjaotuste nihkumine), **[kontseptsioonitriivi](https://en.wikipedia.org/wiki/Concept_drift)** (sisendite ja sihtmuutuja seose muutumine), **andmekvaliteedi** rikkeid (nullid, skeemimuutused, katkised ülesvoolu allikad) ja **jõudluse halvenemist**, mõõdetuna viivitatud tõe vastu, kus see teil on. Seadke häirelävendid, kirjutage käsiraamatud ja ühendage jälgimine oma ümbertreenimise päästikutega. Vaikne halvenemine on klassikaline masinõppe rikkerežiim ja jälgimine on teie ainus kaitse selle vastu.

## Kompromissid: plussid ja miinused

| Otsus | Valik A | Valik B | Kompromiss |
|---|---|---|---|
| Teenindamise muster | Partii | Veebipõhine | Lihtsus ja kulu versus värskus ja viivitus |
| Tunnuste arvutamine | Tunnuste hoidla | Mudelipõhised torustikud | Järjepidevus ja taaskasutus versus seadistuskulu |
| Platvorm | Ostke hallatud MLOps-platvorm | Koostage avatud lähtekoodiga tööriistad | Kiirus ja tugi versus paindlikkus ja lukustus |
| Ümbertreenimine | Ajastatud | Triivi poolt käivitatud | Ennustatavus versus reageerimisvõime ja keerukus |
| Reprodutseeritavuse range | Täielik andmeversioonimine | Kerge jälgimine | Auditi tugevus versus salvestus ja vaev |

Üldine kompromiss on investeering nüüd versus habras olemine hiljem. Raske reprodutseeritavuse ja jälgimise taristu maksab ette vaeva, kuid see hoiab ära palju suurema kulu seletamatutest ebaõnnestumistest, reprodutseerimatutest mudelitest ja õõnestatud usaldusest. Hallatud platvormid kiirendavad meeskondi, kuid võivad luua lukustust; avatud lähtekoodiga virnad pakuvad kontrolli integratsioonitöö hinnaga. Suured organisatsioonid saavad tavaliselt kasu jagatud platvormimeeskonnast, kes peidab selle keerukuse sillutatud tee vaikeväärtuste taha.

## Küsimused meeskonnaga arutamiseks

1. **Kuidas saaksime teada, et juurutatud mudel on vaikselt halvenenud, enne kui klienti või kodanikku kahjustatakse, ja kes selle häire omab?** Vaikne lagunemine on klassikaline masinõppe rikkerežiim: kood jookseb ikka, mudel tagastab ikka enesekindlaid skoore ja kvaliteet libiseb, kui maailm triivib treeningandmetest. Suure meeskonna jaoks, kes käitab palju mudeleid, vajate seda vastatuna mudeli kohta, mitte üks kord kogu parve kohta, sest igal on oma triivi profiil ja oma tõe viivitus. Tooge oma praegused jälgijad andmetriivi, kontseptsioonitriivi ja andmekvaliteedi katkestuste jaoks, häirelävendid ja käsiraamat, mis ütleb, kes reageerib. Reguleeritud keskkondades, kus sildid saabuvad nädalaid hiljem, arutage ajutisi asendussignaale, mida vahepeal jälgida, sest viivitatud tõe ootamine tähendab kahju avastamise ootamist. Kui mudeli triivihäire jaoks pole nimetatud ühtegi omanikku, on see mudel tegelikult jälgimata.

2. **Kui audiitor palub meil reprodutseerida konkreetne ennustus kaheksateist kuud tagasi, kas suudaksime seda tegelikult otsast lõpuni?** Reprodutseeritavus on vastavusnõue, mis peidab end hea inseneeria sees: see laseb asutusel vastata, milline täpselt mudel, treenitud millistel andmetel, millise koodiga, tegi otsuse, mis kedagi mõjutas. Tooge päris näide ja proovige seda jälgida: muutumatu andmehetktõmmis, git-commit, lukustatud sõltuvused ja konteineripilt, salvestatud seemned ja päritolu toorandmetest läbi tunnuste juurutatud mudelini. Signaal on, kas mõni lüli selles ahelas puudub või on käsitsi. Valitsuse ja reguleeritud tööstuste jaoks otsustage säilitusaeg, mida seadus tegelikult nõuab, ja kinnitage, et teie salvestus hoiab päritolu vastatavana kogu selle akna jooksul, sest lünk muudab rutiinse päringu kohtuekspertiisi hädaolukorraks.

3. **Milline on meie reegel mudeli tootmisse edutamiseks ja tagasipööramiseks ning kas seda jõustab register või ainult usaldus?** Valitsemata edutamine on see, kuidas märkmiku eksperimendid tootmisse lekivad ja kuidas halb mudel püsib, sest keegi ei saa seda puhtalt tagasi pöörata. Paljude meeskondade jaoks on küps ja habras erinevus selles, kas mudeliregister väravdab edutamise kohustusliku kinnituse ja hindamisega või saab insener kaalusid käsitsi lükata. Tooge oma praegune edutamistee, tagasipööramismehhanism ja tõendid, et varjujuurutused või kanaarilinnud tegelikult jooksevad enne täisliiklust. Arutage, kas ümbertreenimine on ajastatud või triivi poolt käivitatud ja kas ümbertreenitud mudelid läbivad valideerimisväravad enne juurutamist, sest reaalajaliste andmete ümbertreenimine ilma valideerimiseta võimendab triivi või mürgitamist. Vastus peaks olema jõustatud platvormis, mitte viki lehel, mida inimesed usaldatakse järgima.

4. **Kas ehitame oma MLOps-platvormi avatud lähtekoodiga tööriistadele, ostame hallatud või segame mõlemat ja kes on lukustust kaalunud?** See valik seab lae sellele, kui kiiresti iga tulevane mudel tarnitakse ja kui palju kontrolli säilitate oma andmete ja torustike üle. Hallatud platvorm viib meeskonnad kiiresti tootmisse ja kannab tuge, kuid see võib püüda teie tunnuste definitsioonid, päritolukirjed ja mudeliartefaktid varalisse vormingusse, mida te ei saa kergesti lahkuda; koostatud avatud lähtekoodiga virn hoiab teid teisaldatavana päris integratsiooni- ja hoolduse tööjõu hinnaga. Tooge omamise kogukulu iga tee jaoks (litsents või ehitus, salvestus, arvutus ümbertreenimiseks ja platvormipersonal selle käitamiseks), aus lugemine oma meeskonna suutlikkusest taristut käitada ja konkreetne väljumistest: kas saaksite oma registri, tunnuste hoidla ja päritolu eksportida ja mujal uuesti ehitada? Ettevõtte ja valitsuse keskkondades lisage hankepiirangud ja andmesuveräänsuse reeglid, sest platvorm, mis salvestab treeningandmeid piirkonnas või vormingus, mida teie reguleerija keelab, on diskvalifitseeritud olenemata sellest, kui mugav see on.

5. **Kas meie tunnuste hoidla ja mudeliregister peaksid olema üks tsentraliseeritud platvorm või föderatiivselt meeskonna kaupa ja mida maksab meile täna treening-teenindus-kallutatus?** Tunnuste definitsioonide tsentraliseerimine kõrvaldab kallutatuse, kus tunnust arvutatakse treeningus ühel viisil ja teenindamises teisel, mis on vaikne ja kallis täpsuse kao allikas, kuid üks platvorm võib muutuda kitsaskohaks, mis aeglustab iga meeskonda. Föderatsioon annab meeskondadele autonoomia, korrutades torusüsteemi ja võimalusi, et kaks meeskonda määratlevad sama tunnuse ebajärjekindlalt. Tooge tõendid, kus kallutatus on teid juba hammustanud, mitu meeskonda taaskasutab tunnuseid versus ehitab neid uuesti ja sillutatud tee vaikeväärtused, mida jagatud platvormimeeskond võiks pakkuda. Suure organisatsiooni jaoks kaaluge ühe auditeeritava kirjete süsteemi valitsemiskasu tsentraalse järjekorra tarnekulu vastu ning reguleeritud keskkondades eelistage tsentraliseeritud päritolu, mis laseb audiitoril jälgida mis tahes ennustust täpse tunnusekoodini, mis selle tootis.

6. **Kas oleme sobitanud iga mudeli juurutusmustri selle tegeliku viivituse, värskuse ja suveräänsuse vajadustega või vaikimisi seadnud kõik ühele kujule?** Partii, veebipõhine, voogedastus ja äär kannavad kõik väga erinevat operatiivset kulu ja keerukust ning vale valimine kas kulutab üle reaalajas taristule, mida öine aruanne iial ei vajanud, või näljutab pettuseskooriti värskusest, millest see sõltub. Otsustage töökoormuse kaupa, millist mustrit nõue tegelikult õigustab, ja seiske vastu kõige keerukama valiku standardimisele, sest see tundub kaasaegne. Tooge iga mudeli viivituseelarve, maht, aegunud vastuse hind ja tõe viivitus. Valitsuse ja välitingimustes kaaluge ääre ja kohapealset juurutust tahtlikult, sest andmesuveräänsuse reeglid või katkendlik ühenduvus võivad sundida mudeleid kohalikule riistvarale ja see valik kujundab ümber, kuidas versioonite, jälgite ja tagasi pöörate iga sinna lükatud mudeli.

## Sektori vaade

**Idufirma.** Teie nappim ressurss on inseneeriatähelepanu, seega hoidke MLOps kerge ja ostke see. Jälgige eksperimente lihtsas majutatud tööriistas, kinnitage iga juurutatud mudel selle treeningandmete hetktõmmise ja koodi commit'i külge gitis ning lisage üks odav triivikontroll, mitte platvorm. Jätke tunnuste hoidla ja eritellimus torustikud vahele, kuni teine või kolmas mudel teeb taaskasutuse väärt; habras virn, mida te hooldada ei suuda, uputab teid kiiremini kui puuduv võimekus.

**Väikeettevõte.** Teil tõenäoliselt pole masinõppeplatvormi spetsialisti ja eelarve on kitsas, seega käsitlege MLOps'i kui midagi, mis on manustatud tööriistadesse, mida te juba käitate, mitte süsteemina, mida mehitate. Eelistage hallatud teenust, mis käsitleb versioonimist, juurutamist ja jälgimist teie eest, ning raamistage distsipliini andmehügieeni ja reprodutseeritavuse küsimusena: teadke, milline mudel ja andmed tootsid antud tulemuse, ning säilitage võime tagasi pöörata. Eelistage tarnijaid, kes lasevad teil oma andmeid ja mudeleid eksportida, et hilisem vahetus jääks võimalikuks.

**Suurettevõte.** Probleem on mastaap üle kümnete mudelite ja paljude meeskondade: jagatud tunnuste hoidla, eksperimentide jälgimine ja mudeliregister valitsetud edutamisega, et rühmad lõpetaksid torustike uuesti leiutamise. Eelarvestage platvormimeeskond, kes pakub sillutatud tee vaikeväärtusi, standardiseerige päritolu ja jälgimine, et iga mudel oleks auditeeritav ja iga intsident seletatav, ning hallake ehita-versus-osta ja lukustust tahtlikult liidese taga, mis hoiab aluseks olevad tööriistad vahetatavana. Jõustage valideerimisväravad ja tagasipööramine platvormis, mitte tavas.

**Riigisektor.** Reprodutseeritavus, päritolu ja versioonimine on maskeeritud vastavusnõuded, seega käsitlege neid esmajärgu nõuetena esimesest päevast. Versioonige täpne andmekogum ja kood iga juurutatud mudeli taga, säilitage see päritolu seaduslikult nõutud perioodi jooksul ning olge võimeline reprodutseerima mis tahes ajaloolist ennustust, mis kodanikku mõjutas. Hoidke inimene tagajärgedega otsuseid üle vaatamas, kaaluge ääre ja kohapealset juurutust, kus andmesuveräänsuse reeglid seda nõuavad, ning nõudke, et iga tarnija platvorm annaks teie andmete, tunnuste ja päritolu täieliku teisaldatavuse.

## Näited

**Idufirma.** Väike analüütikaidufirma tarnis oma esimese kliendivoolavuse ennustusmudeli ühe andmeteadlase ja kerge seadistusega. See jälgis eksperimente lihtsas majutatud tööriistas, kinnitas iga juurutatud mudeli selle treeningandmete hetktõmmise ja koodi commit'i külge gitis ning lisas põhilise iganädalase töö, mis võrdles hiljutisi sisendeid treeningjaotusega. Kui andmeallikas muutis oma kuupäevavormingut ja ennustused hakkasid triivima, tabas see lihtne kontroll selle päevadega, mitte pärast vihast kliendikõnet, ja meeskond sai reprodutseerida viimase hea mudeli ning tagasi pöörata.

**Suurettevõte.** Jaepank käitab kümneid krediidi- ja pettusemudeleid. See standardiseeris meeskondade vahel jagatud tunnuste hoidlale, eksperimentide jälgimise teenusele ja mudeliregistrile kohustuslike kinnitusväravatega. Iga tootmises olev mudel jälgitakse tagasi selle treeningandmete hetktõmmiseni ja koodi commit'ini. Pettusemudelid juurutatakse voogedastava hindajana; krediidimudelid jooksevad partiidena. Jälgimiskiht vaatab sisendtriivi ja annab häire, kui andmeallika skeem muutub, mis tabas kord katkise ülesvoolu voo enne, kui see otsuseid rikkus.

**Riigisektor.** Avalike toetuste asutus kasutab masinõppemudelit juhtumite ülevaatuste prioritiseerimiseks. Kuna need otsused mõjutavad kodanike juurdepääsu teenustele, versioonib asutus täpse andmekogumi ja koodi iga juurutatud mudeli taga, säilitab selle päritolu seaduslikult nõutud perioodi jooksul ja suudab nõudmisel reprodutseerida mis tahes ajaloolist ennustust. Mudelid juurutatakse partiina, kus inimene vaatab üle märgitud juhtumid, ja triivijälgija sunnib kohustuslikku ümberhindamist alati, kui sissetulev populatsioon nihkub, nii et mudelit ei rakendata iial vaikselt väljaspool tingimusi, milles seda valideeriti.

## Ärikaalutlused: motivatsioon, ROI ja TCO

MLOps tasub end ära, muutes habrad eksperimendid usaldusväärseteks varadeks. ROI tuleb uute mudelite kiiremast tootmisse jõudmise ajast, vähematest kallitest intsidentidest, vähemast dubleeritud taristust ja võimest käitada paljusid mudeleid väikese platvormimeeskonnaga. Jagatud tunnuste hoidla ja register võivad vähendada mudeli kohta tarneaega dramaatiliselt, sest meeskonnad lõpetavad sama torustiku uuesti ehitamise.

Omamise kogukulu katab platvormi ehituse või litsentsi, salvestuse versioonitud andmete ja mudelite jaoks, arvutuse ümbertreenimiseks ja personali, kes seda kõike käitab. Kaaluge seda mitte-omaksvõtmise kulu vastu: mudelid, mida te ei saa reprodutseerida ega auditeerida, vaiksed rikked, mis kahjustavad kliente või kodanikke, ja regulatiivsed leiud. Reguleeritud keskkondades võib seletamatu mudeli kulu auditis kogu MLOps-investeeringu kääbusse jätta. Esitage juhtkonnale juhtum, raamistades MLOps'i riski vähendamise ja tarne kiirendamisena, mitte üldkuluna: sillutatud tee, mida iga tulevane mudel läbib.

## Antimustrid ja lõksud

- **Märkmikust tootmisse hüpped.** Valitsemata märkmikes treenitud mudelite juurutamine ilma reprodutseeritavuseta.
- **Treening-teenindus-kallutatus.** Erinev tunnusekood treeningus ja teenindamises, põhjustades vaikset täpsuse kadu.
- **Andmeversioonimist pole.** Koodi versioonimine, kuid mitte andmete, nii et käike ei saa reprodutseerida.
- **Juuruta ja unusta.** Mudeli tarnimine ilma jälgimiseta, halvenemise avastamine alles siis, kui kasutajad kurdavad.
- **Ümbertreenimine autopiloodil.** Reaalajaliste andmete automaatne ümbertreenimine ilma valideerimiseta, triivi või mürgitamise võimendamine.
- **Ühekordne taristu.** Iga meeskond ehitab oma torustiku, korrutades kulu ja habrust.
- **Viivitatud siltide eiramine.** Eeldus, et täpsust saab kohe mõõta, kui tõde saabub nädalaid hiljem.

## Küpsusmudel

1. **Algatamine.** Mudelid ehitatud ad hoc märkmikes; käsitsi juurutamine; andmete ega mudelite versioonimist pole; jälgimist pole; mineviku ennustuse reprodutseerimine on aimamine.
2. **Arendamine.** Ilmuvad mõningane eksperimentide jälgimine ja mudeliregister, kuid praktikad varieeruvad meeskonniti; juurutamine on pooleldi automatiseeritud; põhijälgimine katab mõned mudelid; andmeversioonimine on osaline ja päritolul on lüngad.
3. **Standardimine.** Jagatud platvorm tunnuste hoidla, registri, reprodutseeritavate torustike ja otsast lõpuni päritoluga on dokumenteeritud ja jõustatud organisatsiooni ulatuses; triivi ja andmekvaliteedi jälgimine jookseb üle mudelite; edutamine ja tagasipööramine järgivad valitsetud teed, mida iga meeskond kasutab.
4. **Juhtimine.** Parve mõõdetakse lähtetasemete vastu: triivimäärasid, andmekvaliteedi katkestusi, mudeli täpsust viivitatud tõe vastu, treening-teenindus-kallutatust, tootmisse jõudmise aega ja mudeli kohta käitamiskulu jälgitakse mõõdikutena; häirelävendeid ja valideerimisvärawaid jõustatakse tõendite alusel ning iga mudeli tervist vaadatakse üle kindla rütmiga nimetatud omanikuga.
5. **Orkestreerimine.** Elutsükkel on täielikult automatiseeritud, auditeeritav ja kohanduv; triivi poolt käivitatud ümbertreenimine jookseb valideerimisväravate taga; iseteenindusliku sillutatud tee lasevad meeskondadel ohutult tarnida; pidev hindamine seob mudeli jõudluse ärimõõdikutega ja platvorm lõimub tarne, riski ja vastavusega, nii et mudeleid pensionitakse, asendatakse ja piiritletakse rutiinselt ümber, kui andmed ja tingimused nihkuvad.

## Arutelumõtted

- Kuidas tasakaalustada eksperimenteerimisvabadust tootmise reprodutseeritavusega?
- Milline on õige ümbertreenimise päästik (ajakava, triiv või jõudluse kadu) teie kasutusjuhtude jaoks?
- Kui kaua peate säilitama andmete ja mudeli päritolu ning mis seda nõuet juhib?
- Kas tunnuste hoidlad ja registrid peaksid olema tsentraliseeritud platvormid või föderatiivselt meeskonna kaupa?
- Kuidas jälgida täpsust, kui tõeseid silte saabub pikkade viivitustega?
- Millal on ääre juurutus oma lisatud operatiivse keerukuse väärt?

## Põhijäreldused

- Masinõppe käitumine tuleb koodist pluss andmetest pluss mudelitest; versioonige ja valitsege kõiki kolme koos.
- Tunnuste hoidlad, eksperimentide jälgimine ja registrid on reprodutseeritava masinõppe selgroog.
- Päritolu teeb mudelid auditeeritavaks ja intsidendid seletatavaks: hädavajalik reguleeritud keskkondades.
- Valige partii, veebipõhine, voogedastus või äär, et sobitada viivituse, värskuse ja suveräänsuse vajadustega.
- Mudelid halvenevad; triivi, andmekvaliteedi ja lagunemise jälgimine ei ole valikuline.

## Viited ja lisalugemine

- Chip Huyen, *Designing Machine Learning Systems*.
- Andriy Burkov, *Machine Learning Engineering*.
- D. Sculley jt, *Hidden Technical Debt in Machine Learning Systems*.
- Mark Treveil jt, *Introducing MLOps*.
- Valliappa Lakshmanan, Sara Robinson ja Michael Munn, *Machine Learning Design Patterns*.
- Emmanuel Ameisen, *Building Machine Learning Powered Applications*.
