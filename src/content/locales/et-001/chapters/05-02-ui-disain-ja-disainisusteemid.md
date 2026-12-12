# 5.2 UI disain ja disainisüsteemid

## Ülevaade ja motivatsioon

[Kasutajaliidese (UI) disain](https://en.wikipedia.org/wiki/User_interface_design) on käsitöö, mis kujundab seda, mida inimesed näevad ja puudutavad: paigutus, [tüpograafia](https://en.wikipedia.org/wiki/Typography), värv, vahed, juhtelemendid ja olekud. [Disainisüsteem](https://en.wikipedia.org/wiki/Design_system) võtab selle käsitöö ja muudab selle jagatud taaskasutatavaks valitsetud varaks: dokumenteeritud printsiipide, komponentide, mustrite ja tokenite komplektiks, millest iga meeskond ammutab, nii et kogu toode näeb välja ja käitub ühtsena. UI disain otsustab, kuidas üks ekraan peaks välja nägema. Disainisüsteem otsustab, kuidas kümme tuhat ekraani paljude meeskondade üle jäävad sidusaks.

Suure organisatsiooni jaoks on disainisüsteem üksik suurima mõjuga investeering UI kvaliteeti ja tarnekiirusesse. Ilma selleta leiutab iga meeskond uuesti nupud, vormid, modaalaknad ja veakäsitluse, igaüks veidi erinev, igaüht hooldatakse eraldi, iga läheb eraldi katki. Kasutajad maksavad selle eest segaduse ja usaldamatusega; äri maksab selle eest dubleeritud vaeva ja ebaühtlase kvaliteediga. Disainisüsteem muudab ühekordsed disainiotsused taaskasutatavaks kapitaliks: lahendage [ligipääsetavus](https://en.wikipedia.org/wiki/Accessibility), [reageerivus](https://en.wikipedia.org/wiki/Responsive_web_design) ja brändimine ühe korra komponendis ning iga meeskond pärib tulemuse.

Ettevõte ja riik lisavad kaks konkreetset survet. Esiteks mastaap: sajad rakendused, paljud tarnijate ehitatud või ühinemistega omandatud, peavad kõik tunduma ühe organisatsioonina. Teiseks pikaealisus ja muutus: brändid värskendatakse, asutused korraldatakse ümber ja üks platvorm võib vajada mitme brändi või allasutuse teenindamist ühest koodibaasist. Hästi arhitekteeritud disainisüsteem, korraliku teemastamise ja tokeniseerimisega, teeb need ulatuslikud muudatused teostatavaks, mitte katastroofiliseks.

## Põhiprintsiibid

- Järjepidevus vähendab [kognitiivset koormust](https://en.wikipedia.org/wiki/Cognitive_load); nupp peaks välja nägema ja käituma kõikjal ühtmoodi.
- Disainiotsused on varad: jäädvustage need üks kord taaskasutatavate komponentide ja tokenitena.
- Tokenid on visuaalsete otsuste tõeallikas; komponendid tarbivad tokeneid, mitte kunagi kõvasti kodeeritud väärtusi.
- Ligipääsetavus ja reageerivus on ehitatud komponentidesse, mitte ekraani kaupa külge kruvitud.
- Disainisüsteem on toode kasutajatega (arendajad ja disainerid), mitte ühekordne tarne.
- Visuaalne hierarhia suunab tähelepanu: tüüp, värv ja ruum peaksid tegema tähtsuse ilmseks.
- Valitsemine hoiab süsteemi sidusana; panustamine hoiab selle elus.

## Soovitused

### Struktureerige süsteem kihtidena: tokenid, komponendid, mustrid

Disainitokenid on nimetatud platvormist sõltumatud väärtused värvi, vahe, tüpograafia, raadiuse, kõrguse ja liikumise jaoks: aatomilised otsused. Ehitage need tasemetena: primitiivne palett (toorväärtused), semantilised tokenid (`color-action-primary`, `space-inset-md`), mis kannavad tähendust, ja komponenditaseme tokenid seal, kus neid vajate. Komponendid tarbivad semantilisi tokeneid, nii et üks muudatus levib kõikjale. Komponentide kohal asuvad mustrid: tõestatud kompositsioonid, nagu andmetabel, mitmeastmeline vorm või tühiolek. Dokumenteerige kõik kolm kihti ühes kohas, elavate näidete ja kasutusjuhistega.

### Saage visuaalsed põhitõed õigeks

Seadke üles tüpograafiline skaala selge hierarhia ja heldete reavahedega loetavuse jaoks ning hoidke piiratud suuruste ja kaalude komplekti. Määratlege värv süsteemina, piisava kontrastiga ligipääsetavuse jaoks (vt ligipääsetavuse peatükki) ja semantiliste rollidega, mitte toorvärvitoonidega, mis on UI-s laiali pillutatud. Kasutage vahede skaalat ja paigutusruudustikku, et joondus ja rütm püsiksid järjepidevana ilma ekraanipõhise oletamiseta. Visuaalne hierarhia peaks tegema peamise toimingu ja kõige olulisema teabe pilguga ilmseks.

### Kavandage reageerivalt ja mobiil-ees

Kavandage kõigepealt väikseima mõistliku vaatevälja jaoks, seejärel täiustage suuremate ekraanide jaoks. See sunnib teid prioriseerima olulist sisu ja juhtelemente. Kasutage vedelaid paigutusi ja suhtelisi ühikuid, et liidesed kohanduksid mis tahes ekraaniga, mitte hüppaksid mõne fikseeritud murdepunkti vahel. Tehke puutesihid piisavalt suureks ja tagage, et interaktsioonid töötavad puute, hiire ja klaviatuuriga. Eriti riigis eeldage, et märkimisväärne osa teie kasutajatest on väikestel, vanematel või eelarveseadmetel.

### Tehke disaini-arenduse üleandmine ja pariteet esmajärgu mureks

Disainisüsteem tasub end ära ainult siis, kui tarnitud UI vastab ettenähtud disainile ja jätkab vastamist. Püüdke ühe tõeallika poole: disainitööriistast eksporditud tokenid toidavad otse koodi, nii et disainerid ja insenerid viitavad samadele väärtustele. Pakkuge kodeeritud komponenditeeki, mida insenerid tegelikult kasutavad, samade nimede ja atribuutidega nagu disainikomponentidel. Kasutage visuaalset regressioonitestimist (renderdatud UI automaatne võrdlus kinnitatud lähtepiltidega) ja disaini ülevaatuse kontrolle, et triivi tabada. Ja mõõtke „disaini-koodi pariteeti“ selgesõnalise tervisemõõdikuna: süsteemikomponentidest ehitatud UI osakaal versus ühekordne kood.

### Toetage teemastamist ja white-labelit ettevõtte mastaabis

Arhitekteerige mitme brändi jaoks algusest peale, kui on mingit võimalust, et neid vajate. Kuna komponendid tarbivad semantilisi tokeneid, on teema lihtsalt erinev komplekt tokeniväärtusi, nii et brändi värskendus või uus alambränd muutub andmemuudatuseks, mitte koodi ümberkirjutuseks. Toetage heledaid ja tumedaid teemasid, kõrge kontrastsusega režiime ja üürnikupõhist brändingut sama mehhanismi kaudu. Hoidke brändispetsiifiline loogika komponentidest väljas ja suunake see selle asemel tokenikomplektidesse ja konfiguratsiooni.

### Valitsege süsteemi kui toodet

Andke disainisüsteemile pühendatud meeskond, teekaart, versioonimine, muudatuste logi ja tugikanal. Kirjutage välja, kuidas meeskonnad uusi komponente panustavad ning kuidas neid üle vaadatakse ja edutatakse. Tasakaalustage keskset kontrolli (sidususe ja ligipääsetavuse säilitamiseks) panustamismudeliga (et süsteem areneks päris vajadustega, mitte ei muutuks kitsaskohaks). Teavitage aegumistest ja migratsioonidest selgelt ning andke tarbivatele meeskondadele piisavalt ettevalmistusaega.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| Ehitage disainisüsteem | Järjepidevus, kiirus, ligipääsetavus üks kord, lihtsamad ümberbrändimised | Ettetööna ja pidev kulu, vajab pühendatud meeskonda |
| Võtke kasutusele valmis süsteem | Kiire algus, tõestatud mustrid | Üldine välimus, raskem sobitada unikaalse brändi ja vajadustega |
| Range tsentraalne valitsemine | Sidusus, kvaliteet, tagatud ligipääsetavus | Võib meeskondi kitsaskohana takistada, tunduda bürokraatlik |
| Avatud panustamismudel | Areneb päris vajadustega, jagatud omand | Triivi ja ebajärjekindluse risk ilma ülevaatuseta |
| Raske tokeniseerimine ja teemastamine | Odavad ümberbrändimised ja mitme brändi tugi | Rohkem abstraktsiooni, järsem õppimiskõver |

Disainisüsteemid vahetavad ettetööna ja valitsemiskulu pikaajalise järjepidevuse ja kiiruse vastu. Väikese toote puhul ühe meeskonnaga ei pruugi üldkulu end ära tasuda. Suure organisatsiooni jaoks paljude meeskondade ja pikaealiste toodetega ei ole küsimus, kas süsteemi omada, vaid kui palju investeerida ja kuidas seda valitseda. Kõige levinum kahetsus on valitsemisse ja pariteeditööriistadesse alainvesteerimine: süsteem eksisteerib paberil, kuid meeskonnad triivivad sellest vaikselt eemale.

## Küsimused meeskonnaga arutamiseks

1. **Kuidas on meie tokenite arhitektuur tasemestatud ja kas komponentidel on keelatud kasutada kõvasti kodeeritud väärtusi?** Disainisüsteemi kogu tasuvus (odavad ümberbrändimised, mitme brändi teemastamine, ligipääsetavus lahendatud üks kord) sõltub sellest, et komponendid tarbivad semantilisi tokeneid nagu `color-action-primary`, mitte toorvärvitoone ja piksliväärtusi, mis on koodis laiali pillutatud. Otsustage tasemed nüüd: primitiivne palett, tähendust kandvad semantilised tokenid ja komponenditaseme tokenid ainult seal, kus neid tõesti vajate. Üleabstraheerimine on päris risk, seega leppige kokku, kui palju kihte on liiga palju ja kuidas arendaja leiab õige tokeni kiiresti. Tooge oma koodibaasist kõvasti kodeeritud värvide ja vahede grep triivi tõendina. Kui brändiloogika on komponentidesse sisse küpsetatud, muutub ümberbrändimine koodi ümberkirjutuseks konfiguratsioonimuudatuse asemel, mis on täpselt katastroof, mida tokeniseerimine on mõeldud ära hoidma.

2. **Kuidas mõõdame ja kaitseme disaini-koodi pariteeti ning milline tööriistastik tabab triivi automaatselt?** Disainisüsteem, mis eksisteerib ainult disainifailina, on kleebisteleht: insenerid ehitavad niikuinii kõik uuesti ja tarnitud UI lahkneb aeglaselt kavatsusest. Leppige kokku selgesõnaline pariteedimõõdik (süsteemikomponentidest ehitatud UI osakaal versus ühekordne kood) ja ühendage visuaalne regressioonitestimine CI-ga, et renderdatud ekraane võrreldaks kinnitatud lähtepiltidega. See loeb ettevõtte ja riigi mastaabis, sest sajad rakendused, paljud tarnijate ehitatud või ühinemistega päritud, peavad kõik tunduma ühe organisatsioonina. Tooge praegune pariteedinumber ja nimekiri peamistest eritellimuskomponentidest, mida meeskonnad pidevalt uuesti ehitavad. Kui keegi ei oma mõõdikut ega regressioonikomplekti, võidab triiv juba vaikselt.

3. **Kuidas valitseme panustamist, aegumist ja migratsiooni, et süsteem ei muutuks meeskondadele kitsaskohaks ega killustuks?** Range tsentraalne kontroll garanteerib sidususe ja ligipääsetavuse, kuid võib muuta disainisüsteemi meeskonna kitsaskohaks, mille meeskonnad mööda lähevad; avatud panustamine hoiab süsteemi elus, kuid riskib lahknevate variantidega ilma ülevaatuseta. Otsustage panustamistee: kuidas meeskond uut komponenti pakub, kes seda üle vaatab ja kuidas see edutatakse. Sama oluline on leppida kokku, kuidas teavitate katkestavatest muudatustest, sest aegumised ilma migratsioonitoe ja ettevalmistusajata põhjustavad tarbivate meeskondade seiskumist või süsteemi hargnemist. Tooge näiteid komponentidest, mida meeskonnad ehitasid süsteemist väljaspool, ja küsige, miks nad tagasi ei panustanud. Vastus paljastab tavaliselt, kas teie valitsemine on teenus või takistus.

4. **Kuidas garanteerime, et ligipääsetavus lahendatakse üks kord komponentides, ja mis takistab meeskonda tarnimast ligipääsmatut ühekordset lahendust?** Disainisüsteemi tugevaim argument on, et värvikontrast, fookusolekud, klaviatuuri kasutus ja ekraanilugeja semantika lahendatakse üks kord ja päritakse kõikjale, kuid see lubadus variseb kokku hetkel, kui meeskonnad hakkavad oma juhtelemente käsitsi kirjutama. Suure organisatsiooni jaoks asub siin suurim õiguslik ja mainerisk, sest üksainus ligipääsmatu maksevorm või kuupäevavalija võib blokeerida päris kasutajaid ja käivitada kaebusi üle iga toote, mis seda kopeeris. Kaaluge tsentraalset jõustamist (ligipääsetavad komponendid pluss linter või ülevaatuse värav, mis lükkab tagasi toore märgistuse) meeskonna autonoomia vastu ja otsustage, kus asub kõva joon. Tooge ligipääsetavuse auditi tulemused, komponentide nimekiri nende vastavuse olekuga ja arv eritellimusjuhtelementidest, mida meeskonnad süsteemist väljaspool uuesti ehitasid. Ettevõtte ja riigi keskkondades ei ole see viisakus: kohustused nagu WCAG, Section 508 ja EN 301 549 teevad vastavuse hanke- ja auditinõudeks, seega on dokumenteeritud vastavusega komponenditeek ise vastavuse vara.

5. **Mitut brändi, üürnikku ja teemat see süsteem teenindama peab ning kas oleme tokenikihi nende jaoks nüüd arhitekteerinud, mitte hiljem järelpaigaldamas?** Teemastamine on odav, kui selle jaoks kavandasite, ja jõhker, kui mitte, sest bränd või üürnik, mida iial ei ennetatud, sunnib brändiloogika tagasi komponentidesse ja tühistab tokeniseerimise kogu mõtte. Suure meeskonna jaoks kujundab see otsus aastatepikkust tööd: platvorm, mis peab teenindama mitut brändi, heledat ja tumedat teemat, kõrge kontrastsusega režiimi ja üürnikupõhist brändingut, vajab semantilist tokenikihti, mis on piisavalt puhas, et teema on lihtsalt erinev väärtuste komplekt. Tasakaalustage see paindlikkus üleabstraktsiooniga, sest tokenipuu, milles keegi navigeerida ei saa, on oma rike. Tooge nähtavate brändide ja üürnike teekaart, tänaste teemade arv ja kõik komponendid, mis juba lekitavad brändispetsiifilist loogikat. Ettevõtte ja riigi kontekstides lisavad ühinemised, ülevõtmised ja asutuste ümberkorraldused rutiinselt brände, mida te ei planeerinud, seega on mitme brändi jaoks algusest peale arhitekteerimine vahe andmemuudatuse ja mitmeaastase ümberkirjutuse vahel.

6. **Kuidas migreerime pärand- ja tarnijate ehitatud rakendused süsteemile ja kuidas disainisüsteemi meeskonda rahastatakse, et see järgmise eelarvetsükli üle elaks?** Disainisüsteem toob tulu ainult siis, kui päris tooted selle kasutusele võtavad, ometi on kõige raskemini teisendatavad rakendused vanad ja allhangitud, mis seda kõige rohkem vajavad, ning süsteemi hooldav meeskond on sageli esimene, mida eelarvete pingestudes kärbitakse. Suure organisatsiooni jaoks tuleb valida suure paugu ja järkjärgulise migratsiooni vahel ning kuidas panna tarnijad ehitama teie komponentidele, mitte nende ümber. Tooge rakenduste inventuur nende praeguse pariteedi hindega, migratsioonitöö hinnang rakenduse kohta ja lepingulised hoovad, mis teil tarnijate üle on. Ettevõtte ja riigi keskkondades kirjutage disainisüsteemi vastavus hanketingimustesse, et uus tarnijatöö maanduks vaikimisi süsteemil, ning rahastage hooldavat meeskonda kui vastupidavat jagatud taristut, sest süsteem, mis kaotab oma hoidjad ümberkorralduses, triivib aastaga tagasi killustumisse.

## Sektori vaade

**Idufirma.** Kahe-kolme inseneri ja kasvuruumita ärge ehitage valitsetud süsteemi. Kulutage päev või kaks, et määratleda väike komplekt semantilisi tokeneid värvi, vahe ja tüübi jaoks, pluss tosin jagatud komponenti, kõik ühes failis, millele kogu meeskond viitab. Toetuge valmis primitiivsele teegile rasketes osades ja hoidke midagi kõvasti kodeerimata, nii et teie esimene päris ümberbrändimine on tokenimuudatus, mitte ümberkirjutus.

**Väikeettevõte.** Ilma pühendatud disaineri ja kitsa eelarvega ostke, mitte ehitage: võtke kasutusele tõestatud komponenditeek või UI-komplekt ja teemastage see kergelt oma brändile. Teie eesmärk on järjepidev ligipääsetav toode ilma disainisüsteemi meeskonda mehitamata, seega eelistage süsteemi, mis tarnib ligipääsetavuse ja reageerivuse karbis. Seiske vastu kiusatusele seda hargnemisse panna, sest kohandatud koopia, mida te hooldada ei suuda, muutub kohustuseks hetkel, kui ülesvoolu projekt edasi liigub.

**Suurettevõte.** Probleem on sidusus üle paljude meeskondade ja pikaealiste toodete, seega käsitlege disainisüsteemi kui valitsetud jagatud taristut pühendatud meeskonna, versioonimise ja teekaardiga. Jälgige disaini-koodi pariteeti päris mõõdikuna, ühendage visuaalne regressioonitestimine CI-ga ja arhitekteerige tokenikiht mitme brändi ja teema jaoks algusest peale. Eelarvestage valitsemise ja migratsiooni kulu selgesõnaliselt ning hallake kasutuselevõttu portfellina, mitte eeldage, et meeskonnad triivivad süsteemile ise.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad iga valiku. Ligipääsetavuse vastavus standarditele nagu WCAG, Section 508 ja EN 301 549 on õiguslik nõue, mitte eelistus, seega muutub dokumenteeritud vastavusega komponenditeek vastavuse varaks. Eelistage või laiendage jagatud avalikku disainisüsteemi, et kodanikud kohtaksid samu mustreid üle teenuste, kirjutage disainisüsteemi kasutus tarnijalepingutesse ja avaldage oma komponendid ja juhised avalikult, et asutused ja nende tarnijad saaksid neid kasutusele võtta ja nende järgimist nõuda.

## Näited

**Idufirma.** Kahe inseneriga idufirma ehitas nuppe ja vormiväljasid iga uue ekraani jaoks veidi erinevalt uuesti ja toode hakkas välja nägema kokkulappitud. Raskekaalulise süsteemi asemel kulutasid nad kaks päeva, et määratleda väike komplekt semantilisi disainitokeneid värvi, vahe ja tüübi jaoks, pluss umbes tosin jagatud komponenti, kõik ühes failis, millele kogu meeskond viitas. Kuna midagi polnud kõvasti kodeeritud, siis kui nende esimene disainimeelne värvatu pakkus puhtamat paletti, oli värskendus tokenimuudatus, mis maandus üle rakenduse pärastlõunaga, mitte ekraan-ekraani haaval vaev.

**Suurettevõte.** Ülemaailmne tarkvarafirma kümnete tootemeeskondadega ehitas tokeniseeritud disainisüsteemi jagatud kodeeritud komponenditeegiga. Semantilised tokenid lasid neil tarnida täieliku brändi värskenduse üle kõigi toodete nädalatega, mitmeaastase meeskonnapõhise vaeva asemel, sest muudatus oli uus tokenikomplekt, mitte tuhanded kõvasti kodeeritud värvimuudatused. Disaini-koodi pariteet, mida jälgiti armatuurlaua mõõdikuna, tõusis, kui meeskonnad asendasid eritellimuskomponente, mis vähendas dubleeritud UI hooldust.

**Riigisektor.** Riigivalitsus lõi avalike teenuste ühise disainisüsteemi (jagatud komponendid, mustrid ja sissehitatud ligipääsetavus), mis on asutustele kohustuslik. Kodanik, kes liigub maksuteenuse, tervishoiuteenuse ja litsentseerimisteenuse vahel, kohtab sama päist, vormi juhtelemente ja veamustreid, mis loob usaldust ja lühendab õppimiskõverat. Asutused ja nende tarnijad tarnivad kiiremini ja ligipääsetavamalt, sest rasked probleemid lahendatakse tsentraalselt, ning valitsus saab juhiseid või ligipääsetavuse parandusi uuendada üks kord ja lasta neil kõikjale levida.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Disainisüsteemi ROI tuleb dubleerimise kõrvaldamisest ja tarne kiirendamisest. Selle asemel, et iga meeskond kavandaks ja ehitaks samu komponente, komponeerivad nad jagatud teegist, mis mõõdetavalt kiirendab tarnet ja vabastab disainerid ning insenerid tootespetsiifiliseks tööks. Ligipääsetavus ja reageerivus, lahendatud üks kord komponentides, säästavad teile projektipõhise parandamise kulu. Ümberbrändimised ja teemastamine, mis varem võtsid aastaid, võtavad nüüd nädalaid.

TCO osas on kasutuselevõtu kulu pühendatud meeskond, tööriistad ja vaev, mida olemasolevad tooted süsteemile migreerimiseks vajavad. Mittekasutuselevõtu kulu makstakse pidevalt: dubleeritud ehitus ja hooldus üle meeskondade, ebajärjekindlad ja ligipääsmatud UI-d, mis tekitavad tugi- ja õiguslikku riski, ning aeglased kallid ümberbrändimised. Kuna dubleerimine on hajutatud paljude meeskondade eelarvetesse, on seda kerge märkamata jätta: disainisüsteem teeb selle varjatud kulu nähtavaks ja haarab selle ühes kohas.

Juhtumi esitamiseks juhtkonnale kvantifitseerige dubleeritud komponenditöö üle meeskondade, komponeerimisest saadud turuletoomisaja võit ning teie viimase ümberbrändimise kulu ja kestus versus see, mida tokeniseeritud süsteem lubaks. Raamistage süsteem jagatud taristuna mõõdetava kasutuselevõtu mõõdikuga (pariteedi protsent), nii et selle väärtust saab aja jooksul jälgida, mitte lihtsalt väita.

## Antimustrid ja lõksud

- **Disainisüsteem kui kleebisteleht**: staatiline disainifail ilma kodeeritud komponentideta, nii et insenerid ehitavad niikuinii kõik uuesti.
- **Kõvasti kodeeritud väärtused kõikjal**: värvid ja vahed on koodis laiali pillutatud, mis teeb teemastamise ja ümberbrändimise võimatuks.
- **Valitsemise puudumine**: süsteem killustub, kui meeskonnad lisavad lahknevaid variante; järjepidevus erodeerub.
- **Valitsemine ilma panustamiseta**: keskmeeskond muutub kitsaskohaks ja meeskonnad lähevad sellest mööda.
- **Pariteedi eiramine**: kodeeritud UI triivib disainikavatsusest ja keegi ei mõõda vahet.
- **Üleabstraheerimine**: nii palju tokeneid ja kihte, et keegi ei leia ega kasuta õiget.
- **Brändiloogika sisse küpsetatud komponentidesse**: teeb mitme brändi ja teemastamise koodi ümberkirjutuseks konfiguratsioonimuudatuse asemel.
- **Katkestavad muudatused ilma migratsioonitoeta**: tarbivad meeskonnad seiskuvad või hargnevad süsteemi.

## Küpsusmudel

**Tase 1: algatamine.** Iga meeskond ehitab oma UI ad hoc ja reaktiivselt. Jagatud komponente pole, välimus ja käitumine on ebajärjekindlad, värvid ja vahed on kõvasti kodeeritud ekraani kaupa. Iga ümberbrändimine on käsitsi ekraan-ekraani haaval vaev.

**Tase 2: arendamine.** Jagatud stiilijuht või komponenditeek eksisteerib, kuid on osaline, valikuline ja sageli disaini ja koodi vahel sünkroonist väljas. Mõned meeskonnad kasutavad seda, teised mitte, ning põhipraktikad varieeruvad meeskonniti suuresti.

**Tase 3: standardimine.** Tokeniseeritud disainisüsteem hooldatud kodeeritud teegi, dokumentatsiooni ja valitsemisega on dokumenteeritud ja jõustatud kogu organisatsioonis. Komponendid tarbivad semantilisi tokeneid, teemastamist toetatakse ning ligipääsetavus ja reageerivus on sisse ehitatud, mitte ekraani kaupa külge kruvitud.

**Tase 4: juhtimine.** Süsteemi mõõdetakse ja kontrollitakse andmetega lähtetasemete vastu. Disaini-koodi pariteeti jälgitakse selgesõnalise mõõdikuna toote kaupa seatud sihtidega, visuaalne regressioonitestimine töötab CI-s triivi tabamiseks ja ligipääsetavuse vastavust mõõdetakse standardite vastu, mitte ei eeldata. Kasutuselevõtu armatuurlauad näitavad komponentide katvust meeskonna kaupa ning ümberbrändimiste kulu ja kestus on salvestatud, nii et paranemine on aja jooksul nähtav.

**Tase 5: orkestreerimine.** Disainisüsteem on pidevalt paranev toode, mis on lõimitud üle organisatsiooni ja kohandub muutusele. Sellel on versioonimine, teekaart ja töötav panustamismudel, nii et see areneb päris vajadustega. Ümberbrändimised ja uued teemad on rutiinsed tokenimuudatused, mitme brändi ja mitme üürniku teemastamine on normaalne ning meeskond pensionile saadab, piiritleb ümber ja edutab mustreid kasutusandmete tõendite põhjal, toites disainitööriistu ja tarnetorustikke ühest tõeallikast.

## Arutelumõtted

- Kuidas tasakaalustada tsentraalset valitsemist meeskonna autonoomiaga, ilma et üks neist killustaks või kitsaskohaks muutuks?
- Milline on „disaini-koodi pariteedi“ õige mõõdik ja kuidas seda ausana hoida?
- Millal tohib meeskonnal ehitada ühekordse komponendi süsteemi kasutamise asemel?
- Kuidas rahastada ja mehitada disainisüsteemi, et see eelarvetsüklid ja ümberkorraldused üle elaks?
- Kui palju teemastamispaindlikkust on lisatud abstraktsioonikulu väärt?
- Kuidas migreerida pärand- ja tarnijate ehitatud rakendused jagatud süsteemile?

## Põhijäreldused

- Disainisüsteem muudab ühekordsed disainiotsused taaskasutatavaks valitsetud kapitaliks.
- Struktureerige see kihtidena (tokenid, komponendid, mustrid), komponendid tarbivad semantilisi tokeneid.
- Ehitage ligipääsetavus ja reageerivus komponentidesse, et iga meeskond need pärib.
- Käsitlege disaini-koodi pariteeti mõõdetava tervisemõõdikuna, mitte eeldusena.
- Tokeniseerimine teeb ümberbrändimised ja mitme brändi teemastamise andmemuudatuseks, mitte ümberkirjutuseks.
- Valitsege süsteemi kui toodet teekaardi, versioonimise ja panustamismudeliga.
- Ettevõtte ja riigi mastaabis on jagatud süsteem suurima mõjuga saadaolev UI investeering.

## Viited ja lisalugemine

- Brad Frost, *Atomic Design*
- Alla Kholmatova, *Design Systems: A Practical Guide to Creating Design Languages*
- Josef Müller-Brockmann, *Grid Systems in Graphic Design*
- Robert Bringhurst, *The Elements of Typographic Style*
- Ellen Lupton, *Thinking with Type*
- Luke Wroblewski, *Mobile First*
- Ethan Marcotte, *Responsive Web Design*
- Nathan Curtis, kirjutised disainitokenitest ja disainisüsteemi valitsemisest
- W3C Design Tokens Community Group, vormingu spetsifikatsioon
- Valitsuse disainisüsteemid (nt UK Government Design System, U.S. Web Design System) viiterealisatsioonidena
