# 5.6 Esirakenduse inseneeria

## Ülevaade ja motivatsioon

Esirakenduse inseneeria on distsipliin ehitada tarkvara kliendipoolset kihti: koodi, mis töötab brauseris või seadmes ning muudab disainid, sisu ja andmed töötavaks liideseks. See hõlmab raamistiku- ja arhitektuurivalikuid, renderdusstrateegiat, olekuhaldust, jõudlust ja vastupidavust üle päris maailma brauserite, seadmete ja võrgutingimuste tohutu mitmekesisuse. Esirakendus on koht, kus kogu ülesvoolu töö (UX, disain, sisu, ligipääsetavus, rahvusvahelistamine) kas jõuab kasutajani edukalt või laguneb.

Suurte meeskondade jaoks on esirakendus ainulaadselt keeruline, sest see on paljastatud keskkonnale, mida organisatsioon ei kontrolli. Kasutajate brauserid, seadmed, ühendused ja seaded varieeruvad metsikult ning platvorm (veeb) areneb pidevalt. Mastaabis arhitektuurivalikud liituvad. Täna valitud raamistik piirab värbamist, jõudlust ja hooldatavust aastateks ning tuhanded väikesed otsused kimbu suuruse ja renderdamise kohta annavad kokku kogemuse, mille kasutajad tegelikult saavad. Jagatud standardid, komponenditeegid, jõudlusbüdžetid ja arhitektuurimustrid on see, mis hoiab paljusid sõltumatuid meeskondi aeglase, ebajärjekindla ja habras terviku tootmisest.

Ettevõtte ja riigi asjakohasus on terav. Ettevõtted hooldavad pikaealisi rakendusi, kus raamistiku pikaealisus ja hooldatavus loevad rohkem kui uudsus ning kus paljud meeskonnad peavad koostööd tegema. Valitsused teenindavad kogu avalikkust, sealhulgas inimesi vanadel seadmetel, aeglastel või mahupiiranguga ühendustel ja abitehnoloogiatega. See muudab jõudluse, [progressiivse täiustamise](https://en.wikipedia.org/wiki/Progressive_enhancement) ja vastupidavuse mitte valikuliseks lihvimiseks, vaid vaheks teenuse vahel, mis töötab kõigile, ja teenuse vahel, mis välistab vähimsoodsamas olukorras olevad. Valitsuse teenus, mis töötab ainult uusimal telefonil kiire ühendusega, ebaõnnestub oma mandaadis.

## Põhiprintsiibid

- Esirakendus töötab keskkonnas, mida te ei kontrolli; kavandage varieeruvuse ja rikke jaoks.
- Valige pikaealiste süsteemide jaoks igav vastupidav tehnoloogia; optimeerige hooldatavuse ja värbamise jaoks.
- Jõudlus on funktsioon ja paljude kasutajate jaoks juurdepääsu eeltingimus.
- Progressiivne täiustamine: tarnige esmalt töötav põhikogemus, seejärel kihistage täiustused.
- Saatke vähem koodi; kiireim ja töökindlaim kood on kood, mida te ei tarni.
- Sobitage renderdusstrateegia sisutüübi ja kasutaja vajadusega, mitte moega.
- Vastupidavus: liides peaks halvenema sujuvalt, mitte katki minema, kui asjad valesti lähevad.
- Standardid ja platvormi funktsioonid elavad raamistikud üle; toetuge platvormile.

## Soovitused

### Valige raamistikke pikaealisuse ja sobivuse, mitte hüpe järgi

Valige esirakenduse tehnoloogia probleemi, meeskonna, hoolduse horisondi ja värbamisturu põhjal, mitte selle järgi, mis on trendis. Pikaealiste ettevõtte- ja riigisüsteemide jaoks eelistage küpseid hästitoetatud tehnoloogiaid suurte talendibasseinide, stabiilsete väljalasketavade ja selgete uuendustega. Kaaluge raamistiku vahetuse kogukulu: ümberkirjutused on kallid ja riskantsed. Eelistage lähenemisi, mis toetuvad [veebistandarditele](https://en.wikipedia.org/wiki/Web_standards), et teie investeering elaks raamistiku vahetuse üle, ja isoleerige raamistikuspetsiifiline kood piiride taha, et rakendus ei oleks ühe teegi elutsükli pantvang.

### Sobitage renderdusstrateegia vajadusega

Peamised renderdusstrateegiad sobivad igaüks erinevale sisule. Serveripoolne renderdamine (SSR) annab kiire esimese joonistuse ja hea SEO ([otsimootori optimeerimise](https://en.wikipedia.org/wiki/Search_engine_optimization)), ning töötab ilma kliendi JavaScriptita, sobides sisurohketele ja avalikkusele suunatud lehtedele. [Staatilise saidi genereerimine](https://en.wikipedia.org/wiki/Static_site_generator) (SSG) renderdab ette ehitusajal maksimaalse kiiruse ja vahemällu salvestatavuse jaoks, ideaalne harva muutuva sisu jaoks. Kliendipoolne renderdamine (CSR) sobib väga interaktiivsetele rakendustaolistele kogemustele autentimise taga. Voogedastus ja progressiivne hüdreerimine saadavad ja aktiveerivad lehe järk-järgult, et kasutajad näevad ja kasutavad sisu varem. Paljud suured süsteemid segavad neid marsruudi kaupa, mitte ei vali ühte globaalselt. Hallake olekut tahtlikult: hoidke serveri olekut, URL-i olekut ja kohalikku UI olekut eraldi ning vältige kõige ülemäärast tsentraliseerimist ühte rasket globaalsesse hoidlasse.

### Käsitlege jõudlust eelarvestatud mõõdetud distsipliinina

Võtke kasutusele jõudlusbüdžetid (selgesõnalised piirid kimbu suurusele, päringute arvule ja võtmemõõdikutele) ja jõustage need CI-s, et regressioonid ebaõnnestuksid ehitusel. Jälgige Core Web Vitals'it (laadimine, interaktiivsus ja visuaalne stabiilsus) päris kasutajate seirega päris seadmetest ja võrkudest, mitte ainult laboritestidega kiiretel masinatel. Vähendage JavaScripti agressiivselt: jagage kood tükkideks ja [laadige laisalt](https://en.wikipedia.org/wiki/Lazy_loading), et kasutajad laadivad alla ainult selle, mida antud vaade vajab, lükake mittekriitiline töö edasi ja eelistage platvormi võimalusi raskete teekide asemel. Optimeerige pilte ja fonte, salvestage tõhusalt vahemällu ja mõõtke representatiivsetel madala klassi seadmetel ja aeglastel ühendustel.

### Ehitage progressiivse täiustamise ja vastupidavusega

Alustage lähtetasemest, mis töötab semantilise HTML-iga ja minimaalse või puuduva JavaScriptiga, seejärel täiustage võimekatele klientidele. See tagab, et põhiülesanne jääb võimalikuks, kui skriptid ei lae, seade on vana või võrk on ebakindel, mis on levinud reaalsus, mitte äärejuhtum. Käsitlege vigu sujuvalt: näidake kasulikke olekuid laadimise, tühja, vea ja võrguühenduseta tingimuste jaoks tühjade ekraanide või lõputute spinnerite asemel. Teenuste jaoks, millest inimesed sõltuvad, kaaluge võrguühenduseta-esmalt tehnikaid, et rakendus jääks katkendliku ühenduvuse ajal kasutatavaks, sünkroonides, kui ühendus naaseb.

### Tagage brauseriteülene, seadmeteülene ja abitehnoloogia ühilduvus

Testige brauserite, seadmete ja abitehnoloogiatega, mis teie kasutajatel tegelikult on, lähtudes päris analüütikast, mitte meeskonna enda masinatest. Kasutage progressiivset täiustamist ja funktsioonituvastust, mitte eeldage, et uusimad platvormi funktsioonid on kõikjal saadaval. Ehitage [reageerivalt](https://en.wikipedia.org/wiki/Responsive_web_design) (vt disainisüsteemi peatükki), nii et üks koodibaas teenindab telefone töölaudadeni. Lõimige ligipääsetavus ja rahvusvahelistamine esirakenduse arhitektuuri algusest peale, mitte hilisemate voorudena.

### Valitsege esirakendust jagatud taristuna

Pakkuge jagatud komponenditeeke, linterdamist, vormindamist ja ehitustööriistu, et meeskonnad oleksid järjepidevad ja produktiivsed. Looge arhitektuurijuhised (kuidas rakendusi struktureerida, olekut hallata ja kimpe jagada) ning CI-s jõustatud jõudlusbüdžetid. Väga suurte esirakenduste jaoks kaaluge modulaarseid või mikroesirakenduse arhitektuure, mis lasevad meeskondadel sõltumatult juurutada, kuid kaaluge hoolikalt lisatud keerukust ja jõudluskulu, sest need ei ole tasuta.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| Populaarne küps raamistik | Suur talendibassein, stabiilne, toetatud | Võib kanda pärandkaalu; aeglasem uusimate funktsioonide kasutuselevõtt |
| Uusim raamistik | Kaasaegsed funktsioonid, jõudluse kasv | Vahetusrisk, väike talendibassein, ebakindel pikaealisus |
| SSR / SSG | Kiire esimene joonistus, SEO, töötab ilma JS-ita | Serveri või ehituse keerukus, vahemälu väljakutsed |
| CSR (SPA) | Rikkalik interaktiivsus, rakendustaoline tunne | Aeglane esimene laadimine, JS-sõltuv, SEO ja vastupidavuse kulu |
| Raske kliendipoolne JavaScript | Rikkalikud funktsioonid | Kehv jõudlus madala klassi seadmetel, habras |
| Progressiivne täiustamine | Vastupidav, kaasav, töötab kõikjal | Rohkem kavandivaeva töötava lähtetaseme määratlemiseks |
| Mikroesirakendused | Sõltumatud meeskonna juurutused, skaala | Keerukus, dubleeritud sõltuvused, jõudluse üldkulu |

Korduv kompromiss on rikkalikkus ja arendaja mugavus versus ulatus, jõudlus ja vastupidavus. Rasked kliendipoolsed lähenemised on kiirete masinate peal ehitamiseks ja demonstreerimiseks meeldivad, kuid need välistavad kasutajad nõrkadel seadmetel ja võrkudel. Ettevõtte ja eriti riigi publiku jaoks kallutage tasakaalu jõudluse, progressiivse täiustamise ja vastupidavuse poole, sest kasutajate välistamise kulu on kõrge ja sageli vaieldamatu.

## Küsimused meeskonnaga arutamiseks

1. **Kuidas isoleerime raamistikuspetsiifilise koodi, et rakendus ei oleks ühe teegi elutsükli pantvang?** Pikaealiste ettevõtte- ja riigisüsteemide jaoks on raamistiku vahetus suurim välditav kulu: ümberkirjutus on kallis ja riskantne ning täna trendikas teek piirab värbamist ja hooldust aastateks. Veebistandarditele toetumine ja raamistikuspetsiifilise koodi panemine selgete piiride taha tähendab, et teie äriloogika ja sisu elavad üle järgmise raamistiku vahetuse. Otsustage, kus need õmblused on ja kas uus insener oskaks platvormikoodi raamistikukoodist eristada. Tooge hinnang sellele, mis teie viimane raamistiku migratsioon maksis või mis kerkiv maksab. Kui teie põhiloogika on ühe teegi API-dega kokku keevitatud, hinnake see sidestus enne raamistikuvaliku kaitsmist.

2. **Kas sobitame renderdusstrateegia marsruudi kaupa või sunnime kogu tootele peale ühe strateegia?** Serveripoolne renderdamine annab kiire esimese joonistuse ja töötab avaliku sisu jaoks ilma kliendi JavaScriptita, staatiline genereerimine maksimeerib kiirust harva muutuvate lehtede jaoks ning kliendipoolne renderdamine sobib interaktiivsetele rakendustaolistele pindadele sisselogimise taga. Ühe globaalselt peale sundimine kas aeglustab avalikke lehti raske JavaScriptiga või üleinseneerib lihtsa sisulehe. See on ulatuse küsimus riigi jaoks, kus teenus, mis töötab ainult pärast suure kimbu laadimist, välistab kasutajad vanadel seadmetel ja aeglastel ühendustel. Tooge oma võtmemarsruudid ja märgistage igaüks strateegiaga, mida see täna tegelikult kasutab. Kui avalik leht vajab sisu näitamiseks JavaScripti, otsustage, kas see on tahtlik valik või õnnetus.

3. **Kui distsiplineeritud on meie olekuhaldus ja kas tsentraliseerime kõike üle ühte rasket globaalsesse hoidlasse?** Serveri oleku, URL-i oleku ja kohaliku UI oleku eraldi hoidmine takistab sidestust ja uuesti joonistamise tormi, mis teevad suured esirakendused aeglaseks ja habras, ometi on ahvatlev vaikeväärtus kõik ühte globaalsesse hoidlasse visata. See liitub mastaabis, kus paljud meeskonnad, kes ühte jagatud hoidlat puudutavad, loovad varjatud sõltuvusi ja ettearvamatut jõudlust. Leppige kokku, kuhu iga olekuliik kuulub ja mis globaalsesse hoidlasse ei kuulu. Tooge komponent, mis joonistab end rohkem uuesti, kui peaks, ja jälgige, miks. Kui vastus on paisunud keskne hoidla, otsustage piirid enne, kui sidestus kõveneb.

4. **Millised on meie jõudlusbüdžetid, kas need ebaõnnestuvad CI ehitusel ja kas neid mõõdetakse seadmetel, mis meie kasutajatel tegelikult on?** Büdžett, mida keegi ei jõusta, on soov, ja büdžett, mida mõõdetakse ainult meeskonna kiiretel sülearvutitel, kirjeldab kasutajat, keda pole olemas. Suure organisatsiooni jaoks on büdžetid ainus mehhanism, mis hoiab kimbu suurust ja Core Web Vitals'it kontrolli all, kui kümned meeskonnad lisavad funktsioone jagatud pinnale, sest ükski üksik ülevaataja ei saa iga regressiooni silmaga tabada. Konkureeriv surve on tarnekiirus: kõva ehitusrike mõne kilobaidi pärast tundub takistavana, kuni hindate loobumist, mida see ära hoiab. Tooge oma praegused büdžetid, päris kasutajate seire andmed madala klassi seadmetelt ja aeglastelt ühendustelt ning nimekiri väljalasetest, kus regressioon läbi libises. Riigis, kus mandaat on teenindada kogu avalikkust, sealhulgas vanu telefone ja mahupiiranguga andmeid kasutavaid inimesi, siduge büdžett oma kasutajate aeglaseima kümnendikuga, mitte mediaaniga, ja tehke CI värav vaieldamatuks.

5. **Millised meie teenused peavad töötama ilma kliendi JavaScriptita ja kas oleme seda teed tegelikult testinud?** Progressiivset täiustamist on lihtne väita ja lihtne vaikselt katki teha, sest täiustatud tee on see, mida arendajad iga päev kasutavad, samal ajal kui lähtetase mädaneb testimata. Selle tahtlik otsustamine loeb mastaabis, sest paljud meeskonnad, kes ühele platvormile tarnivad, eeldavad igaüks, et skriptid alati laevad, kui jagatud standard ei ütle teisiti, ning üks kõva sõltuvus võib katkestada põhiülesande igaühele, kelle kimp ebaõnnestub. Kompromiss on päris: töötav JavaScriptita lähtetase maksab kavandivaeva ja piirab, kuidas interaktiivsust ehitate. Tooge oma kriitilised kasutajateekonnad, test, mis laeb igaühe keelatud või ebaõnnestunud skriptidega, ja tõendid selle kohta, kui sageli skriptid tegelikult väljal laadimata jäävad. Avaliku teenuse jaoks ei ole toetuse või maksu vorm, mis variseb kokku, kui üks skript aegub, halvenenud kogemus, vaid kodanik, kes ei saa õiguslikku kohustust täita, seega käsitlege lähtetaset vastavusnõudena, mitte kena lisana.

6. **Millal mikroesirakendused tegelikult oma keerukuse eest tasuvad ja kes otsustab enne, kui meeskond ühe järele haarab?** Sõltumatud meeskonna juurutused on ahvatlevad, kuid mikroesirakendused kannavad hajussüsteemi keerukust, dubleeritud sõltuvusi ja jõudlusmaksu, mida kasutajad maksavad aeglasemates laadimistes. Ilma jagatud otsustuspunktita võtavad ambitsioonikad meeskonnad need organisatsioonilise mugavuse pärast kasutusele kaua enne, kui mastaap kulu õigustab, ja kogu toode pärib üldkulu. Konkureeriv kaalutlus on autonoomia: meeskonnad, kes tarnivad ühel jagatud koodibaasil, võivad üksteist blokeerida ja tõelises mastaabis on see sidestus oma kallis probleem. Tooge pinda puudutavate meeskondade arv, juurutuskonflikt, mida täna tegelikult kogete, ja mõõdetud hinnang kasulikule koormuse dubleerimisele, mille jaotus sisse tooks. Ettevõtte ja riigi platvormide jaoks, kus arhitektuuriotsused seovad paljusid meeskondi aastateks ja peavad auditi ning üleandmise üle elama, nõudke selgesõnalist dokumenteeritud läve ja omanikku, kes liikumise heaks kiidab, selle asemel et lasta igal meeskonnal isoleeritult otsustada.

## Sektori vaade

**Idufirma.** Kiirus ja ulatus loevad mõlemad, kui iga registreerumine loeb, seega seiske vastu raskele ühelehelisele rakendusele avalike lehtede jaoks. Renderdage oma turundus- ja registreerumisvoog serveris, et need laeksid kiiresti keskklassi telefonidel ja ebakindlatel andmesidevõrkudel, mida teie varased kliendid kasutavad, ning varuge kliendipoolne interaktiivsus rakenduse jaoks sisselogimise taga. Seadke CI-s üks lihtne kimbu suuruse büdžett, et hooletu sõltuvus ei saaks lehte vaikselt paisutada, ja toetuge veebistandarditele, et väikest koodibaasi hooldatavana hoida, kui värbate.

**Väikeettevõte.** Ilma pühendatud esirakenduse spetsialisti ja kitsa eelarvega eelistage hästitoetatud peavoolu raamistikku või hostitud saidiehitajat kõigele eritellimusele, et värbada suurest talendibasseinist ja osta hooldust, mitte mehitada seda. Raamistage valik vastupidavusena: odavaim valik on see, mida te ei ole sunnitud kahe aasta pärast ümber kirjutama. Nõudke kiireid mobiilisõbralikke lehti ja ligipääsetavat märgistust karbist välja, sest aeglane või katkine kassa maksab teile kliente, keda te endale kaotada ei saa.

**Suurettevõte.** Probleem on järjepidevus üle paljude meeskondade: jagatud komponenditeek, kokkulepitud arhitektuurimustrid, linterdamine ja ehitustööriistad ning CI-s jõustatud jõudlusbüdžetid, et ükski meeskond ei saaks tervikut vaikselt halvendada. Valige raamistikke pikaealisuse ja värbamise, mitte uudsuse põhjal, isoleerige raamistikuspetsiifiline kood piiride taha järgmisest migratsioonist ellujäämiseks ja sobitage renderdusstrateegia pinna kaupa. Hallake esirakendust jagatud taristuna päris kasutajate seire, valitsemise ja auditeeritava registriga selle kohta, miks iga arhitektuurivalik tehti.

**Riigisektor.** Teenindate kogu avalikkust, sealhulgas inimesi vanadel seadmetel, aeglastel või mahupiiranguga ühendustel ja abitehnoloogiatega, seega on progressiivne täiustamine ja jõudlus kohustused, mitte lihvimine. Tehke töötav JavaScriptita lähtetase kõvaks reegliks kodanikule suunatud teenustes, eelarvestage lehti aeglaseimate kasutajate, mitte mediaani järgi ja hoidke põhiülesanne lõpetatavana, kui skript ebaõnnestub. Hanked ja läbipaistvus kehtivad: eelistage vastupidavat standarditele toetuvat tehnoloogiat, mis väldib ühe tarnija lukustust, dokumenteerige ligipääsetavuse ja jõudluse nõuded lepingutes ning suutke näidata, et teenus töötab vähimsoodsamas olukorras kasutajale, mitte ainult demoseadmel.

## Näited

**Idufirma.** Seemnejärgu idufirma oli kiusatuses ehitada oma turundussait ja registreerumisvoog raske ühelehelise rakendusena, kuid nende sihtkliendid olid ostjad, sageli keskklassi telefonidel ebakindlal mobiilsidel. Kaks asutajat renderdasid selle asemel avalikud lehed serveris, et need laeksid kiiresti ja töötaksid enne mis tahes JavaScripti käivitumist, ning varusid kliendipoolse interaktiivsuse rakenduse jaoks sisselogimise taga. Nad seadsid CI-s lihtsa kimbu suuruse büdžeti, et hooletu sõltuvus ei saaks lehte vaikselt paisutada. Lahja kiire esimene laadimine parandas mõõdetavalt registreerumisi ja veebistandarditele toetumine hoidis nende väikese koodibaasi hooldatavana, kui nad värbasid.

**Suurettevõte.** Finantsteenuste firma moderniseeris laialivalguva hulga sisemisi ja kliendirakendusi, standardiseerides küpse raamistiku, jagatud komponenditeegi ja CI-s jõustatud jõudlusbüdžetid. Renderdusstrateegia valiti pinna kaupa: serveris renderdatud vahemällu salvestatavad lehed avaliku turunduse ja sisu jaoks ning kliendis renderdatud rakendus sisselogimise taga interaktiivsete armatuurlaudade jaoks. Kimbu büdžetid ja päris kasutajate seire tabasid regressioone enne väljalaset, hoides laadimisajad kiired üle firma paljude meeskondade ja vähendades raamistiku vahetuse riski, mis oli varem sundinud kalleid ümberkirjutusi.

**Riigisektor.** Riikliku digiteenistuse meeskond ehitas kodanikule suunatud teenused progressiivse täiustamisega kõva reeglina: iga teenus töötab esmalt semantilise HTML-i ja serveripoolse renderdusega ning JavaScript ainult täiustab. See garanteerib, et teenus toimib vanadel telefonidel, aeglastel maaühendustel ja abitehnoloogiatel, populatsioonidel, mida valitsus välistada ei saa. Jõudlusbüdžetid hoiavad lehed kerged ja kiired madala klassi seadmetel ning sujuv halvenemine tähendab, et ebaõnnestunud skript ei takista kunagi kedagi toetustaotlust lõpetamast. Tulemus on teenus, mis on kiire, vastupidav, ligipääsetav ja kasutatav kogu avalikkusele.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Esirakenduse inseneeria valikud juhivad tulu, ulatust ja kulu. Jõudlus on otse seotud konversiooni, kaasatuse ja ülesande lõpetamisega. Kiiremad kogemused edestavad mõõdetavalt aeglasemaid ja nõrkadel seadmetel kasutajate jaoks on jõudlus joon teenuse kasutamise ja loobumise vahel. Progressiivne täiustamine ja seadmeteülene tugi laiendavad adresseeritavat publikut, mis on riigi jaoks mandaat ja ettevõtte jaoks turuosa. Terved raamistiku- ja arhitektuurivalikud vähendavad ümberkirjutuste sagedust ja kulu, mis on esirakenduse inseneeria suurim välditav kulu.

TCO osas on kasutuselevõtu kulud jõudlusbüdžettide ja testimise distsipliin, progressiivse täiustamise vaev ning investeering jagatud tööriistadesse ja komponenditeekidesse. Mittekasutuselevõtu kulu makstakse aeglastes kogemustes, mis kaotavad kasutajaid ja tulu, madala klassi ja abitehnoloogia kasutajate välistamises (riigis õigusliku kokkupuutega), habrastes rakendustes, mis väljal katki lähevad, ning kalleis raamistiku vahetustes ja ümberkirjutustes, mida juhib trendide jälitamine. Esirakenduse probleemid ilmnevad hajusa loobumise ja tugikoormusena, mitte ühe eelarvereana, seega on neisse lihtne alainvesteerida.

Juhtumi esitamiseks juhtkonnale siduge Core Web Vitals ja laadimisajad konversiooni- ning lõpetamislehtritega, kvantifitseerige rasked kliendipoolsed lähenemised välistatud kasutajad ja hinnake minevaste või lähenevate ümberkirjutuste kulu vastupidava standarditele toetuva arhitektuuri stabiilsuse vastu. Raamistage jõudlusbüdžetid ja progressiivne täiustamine riski vähendamise ja ulatuse laiendamisena.

## Antimustrid ja lõksud

- **Raamistiku jälitamine**: ümberkirjutamine uusimale teegile, vahetuse tekitamine ilma kasutajakasuta.
- **Ainult JavaScripti kogemused**: miski ei tööta, kuni suur kimp laeb ja käivitub, välistades paljusid kasutajaid.
- **Ainult kiirete seadmete testimine**: meeskonna lipulaevsülearvutid peidavad päris kasutajakogemuse.
- **Kimbu suuruse eiramine**: piiramatu sõltuvuste kasv, kuni lehed on kõikjal aeglased.
- **Jõudlusbüdžeti puudumine**: regressioonid kogunevad vaikselt väljalase väljalaske haaval.
- **Tühja ekraani rikked**: laadimise, tühja, vea või võrguühenduseta olekuid pole; ebaõnnestunud päring rikub lehe.
- **Ülemäära tsentraliseeritud globaalne olek**: kõik ühes hoidlas, tekitades sidestust ja uuesti joonistamise tormi.
- **Enneaegsed mikroesirakendused**: hajussüsteemi keerukus ja dubleeritud koormused ilma mastaabita, mis neid õigustaks.
- **Ligipääsetavuse ja i18n-i eiramine arhitektuuris**: nende hilisem külge kruvimine suure kuluga.

## Küpsusmudel

**Tase 1: algatamine.** Ad hoc esirakendus meeskonna kaupa ilma jagatud standarditeta. Raske kliendipoolne kood, jõudlusbüdžette pole, testitud ainult meeskonna enda seadmetel. Raamistikuvalikud tehakse eelistuse või hüpe järgi ja ebaõnnestunud skript võib jätta kasutajad tühja ekraani vahtima.

**Tase 2: arendamine.** Mõned meeskonnad võtavad kasutusele jagatud tööriistad ja komponenditeegi, kuid praktika on organisatsioonis ebajärjekindel. Jõudlust mõõdetakse aeg-ajalt, mitte ei eelarvestata ega jõustata. Renderdusstrateegia on sageli ühtne sõltumata sisutüübist ning seadmeteülene testimine on piiratud ja käsitsi.

**Tase 3: standardimine.** Raamistik ja arhitektuur valitakse tahtlikult pikaealisuse jaoks ning valikud on dokumenteeritud ja jõustatud kogu organisatsioonis. Renderdusstrateegia on sobitatud pinna kaupa, progressiivne täiustamine ja sujuv halvenemine on standard ning jagatud komponenditeegid, linterdamine ja ehitustööriistad kehtivad igale meeskonnale. Brauseriteülene, ligipääsetavus ja rahvusvahelistamine on sisse ehitatud, mitte külge kruvitud.

**Tase 4: juhtimine.** Esirakendust mõõdetakse ja kontrollitakse andmetega. Jõudlusbüdžetid on CI-s jõustatud nii, et regressioonid ebaõnnestuvad ehitusel, ning Core Web Vitals'it jälgitakse päris kasutajate seirega päris madala klassi seadmetest ja aeglastelt ühendustelt selgesõnaliste lähtetasemete vastu. Kimbu suurust, vea- ja võrguühenduseta olekute katvust ning aeglaseimatel ühendustel teenindatud kasutajate osakaalu raporteeritakse ja vaadatakse üle, nii et otsused põhinevad tõenditel, mitte arvamusel.

**Tase 5: orkestreerimine.** Jõudlust, vastupidavust ja ulatust parandatakse pidevalt ning need on seotud äritulemustega üle kogu organisatsiooni. Esirakendus toetub veebistandarditele vastupidavuse jaoks, isoleerib raamistikusõltuvused nii, et migratsioonid on odavad, ning arendab arhitektuuri adaptiivselt, kui seadmed, platvorm ja päris kasutajate andmed nihkuvad. Kogu avalikkus ja kõik seadmed on esmajärgu kodanikud ning esirakenduse praktika on lõimitud disaini, ligipääsetavuse ja toote planeerimisega, mitte käsitletud eraldi murena.

## Arutelumõtted

- Kuidas otsustate, millal raamistiku migratsioon on oma kulu ja riski väärt?
- Millised Core Web Vitals ja kimbu büdžetid peaksid olema kõvad ehitust ebaõnnestuvad läved?
- Kus on progressiivne täiustamine hädavajalik ja kus on kliendipoolne rakendus vastuvõetav?
- Kuidas hoida esirakenduse arhitektuur järjepidevana üle paljude autonoomsete meeskondade?
- Millal mikroesirakendused tegelikult oma keerukuse eest tasuvad?
- Kuidas peaks päris seadme ja aeglase võrgu testimine olema torustikku ehitatud?

## Põhijäreldused

- Esirakendus töötab keskkonnas, mida te ei kontrolli: kavandage varieeruvuse ja rikke jaoks.
- Valige pikaealiste süsteemide jaoks vastupidav hästitoetatud tehnoloogia; toetuge veebistandarditele.
- Sobitage renderdusstrateegia (SSR, SSG, CSR, voogedastus) sisu ja vajadusega, sageli segatuna marsruudi kaupa.
- Käsitlege jõudlust eelarvestatud mõõdetud distsipliinina, mida jõustatakse CI-s päris kasutajate andmetega.
- Ehitage progressiivse täiustamisega, et põhikogemus töötaks kõikjal.
- Tarnige vähem JavaScripti; jagage kood tükkideks, laadige laisalt ja eelistage platvormi võimalusi.
- Eriti riigi jaoks on jõudlus ja vastupidavus õiglase juurdepääsu eeltingimused.

## Viited ja lisalugemine

- Jeremy Keith, *Resilient Web Design*
- Aaron Gustafson, *Adaptive Web Design* (progressiivne täiustamine)
- Steve Souders, *High Performance Web Sites*
- Ilya Grigorik, *High Performance Browser Networking*
- Addy Osmani, kirjutised jõudlusest, koodi jagamisest ja JavaScripti kulust
- Google, *Web Vitals* ja web.dev jõudlusjuhised
- MDN Web Docs, veebiplatvormi ja progressiivse täiustamise viited
- Alex Russell, esseed JavaScripti kulu ja seadmete mitmekesisuse kohta
- UK Government Digital Service, progressiivse täiustamise ja esirakenduse juhised
- WHATWG HTML Living Standard ja W3C veebiplatvormi spetsifikatsioonid
