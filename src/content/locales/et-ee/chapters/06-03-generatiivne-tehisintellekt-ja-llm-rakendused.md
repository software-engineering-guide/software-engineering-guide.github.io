# 6.3 Generatiivne tehisintellekt ja LLM-rakendused

## Ülevaade ja motivatsioon

[Generatiivne tehisintellekt](https://en.wikipedia.org/wiki/Generative_artificial_intelligence) ja eriti [suured keelemudelid](https://en.wikipedia.org/wiki/Large_language_model) (LLM-id) suudavad toota sujuvat teksti, koodi, kokkuvõtteid ja struktureeritud andmeid loomuliku keele juhistest. See teeb need võimsateks ehituskivideks assistentide, otsingu, dokumenditöötluse ja automatiseerimise jaoks. Kuid need tugevused tulevad eristuva riskiprofiiliga. LLM-id on tõenäosuslikud. Nad võivad toota enesekindlaid valesid ([hallutsinatsioonid](https://en.wikipedia.org/wiki/Hallucination_(artificial_intelligence))). Nad on tundlikud selle suhtes, kuidas neid viipate. Ja nad avavad uusi ründepindu, näiteks [viiba süstimine](https://en.wikipedia.org/wiki/Prompt_injection) (sisenditesse smugeldatud pahatahtlikud juhised mudeli käitumise kaaperdamiseks). Seega on töökindlate LLM-rakenduste ehitamine vähem mudeli ja rohkem selle ümber oleva inseneeria küsimus: kuidas annate konteksti, põhjendate vastuseid usaldusväärsete teadmistega, piirate väljundeid ja hindate kvaliteeti.

Suurte meeskondade jaoks nõuavad LLM-rakendused uusi mustreid, mis erinevad nii traditsioonilisest tarkvarast kui ka klassikalisest masinõppest. Sageli puudub treeningusamm. Selle asemel kujundavad käitumist viiped, otsitud kontekst, tööriistade definitsioonid ja kaitsepiirded (käitusaegsed kontrollid, mis piiravad mudeli sisendeid ja väljundeid). See nihutab inseneeriavaeva kontekstihalduse, otsingu kvaliteedi, orkestreerimise ja hindamise poole. LLM-e mastaabis kasutuselevõtvad ettevõtted vajavad jagatud mustreid, et iga meeskond ei avastaks samu rikkerežiime raskel teel uuesti.

Valitsus ja reguleeritud organisatsioonid seisavad silmitsi lisanõuetega. LLM, mis fabritseerib poliitikaviite või lekitab tundlikke andmeid, ei ole pelgalt viga; see võib olla õiguslik või ohutusintsident. Need keskkonnad vajavad põhjendamist autoriteetsetes allikates, ranget väljundite valideerimist, inimjärelevalvet tagajärgedega väljundite üle ja selgeid kirjeid selle kohta, mida süsteemilt küsiti ja mida see tootis. Selle peatüki tehnikad (otsinguga täiendatud genereerimine, kaitsepiirded ja range hindamine) on see, mis teeb LLM-id piisavalt ohutuks kõrge panusega kontekstides juurutamiseks. Anthropicu Claude'i mudelid on üks juhtiv valik mitme suutliku pakkuja seas; siinsed praktikad kehtivad olenemata sellest, millise mudeli valite.

## Põhiprintsiibid

- Põhjendage mudelit usaldusväärsete teadmistega, mitte toetudes sellele, mida see pähe õppis.
- Käsitlege viipasid ja konteksti inseneeritud, versioonitud artefaktidena, mitte äraviskatavate stringidena.
- Eeldage, et mudel võib eksida või olla manipuleeritud; valideerige väljundeid ja piirake tegevusi.
- Andke mudelile ainult kontekst ja tööriistad, mida see vajab, mitte rohkem, et vähendada viga ja ründepinda.
- Hinnake pidevalt võrguühenduseta testkomplektide, võrgus mõõdikute ja inimliku otsustusega.
- Hoidke inimesed tsüklis tagajärgedega väljundite jaoks.
- Kavandage mudelit kui usaldamatut komponenti usaldatud süsteemis.

## Soovitused

### Inseneerige viipasid ja hallake konteksti tahtlikult

Käsitlege viipasid koodina: hoidke neid versioonihalduses, vaadake muudatused üle ja testige neid näidete komplekti vastu. Struktureerige iga viip selgelt: roll ja ülesanne, piirangud, vorminduse nõuded ja näited seal, kus need aitavad. Käsitlege kontekstiakent (fikseeritud tekstilõik, mida mudel korraga arvestada saab) napi ressursina. Lisage kõige asjakohasem teave, järjestage see läbimõeldult ja eemaldage müra, sest ebaoluline või liigne kontekst halvendab kvaliteeti ja tõstab kulu. Mitmekäigulistes rakendustes hallake vestluse olekut selgesõnaliselt, võttes ajalugu kokku või kärpides, et püsida piirides, säilitades samal ajal olulise. Eelistage selgeid juhiseid ja vähese näite näiteid (käputäis läbitöötatud demonstratsioone, mis on viibasse lisatud) keerukate trikkide asemel, mis lähevad katki hetkel, kui mudel muutub.

### Põhjendage vastuseid otsinguga täiendatud genereerimisega (RAG)

Teadmistemahukate ülesannete jaoks otsige usaldusväärsest korpusest asjakohased dokumendid ja andke need mudelile kontekstina, öeldes sellele, et vastata ainult sellest materjalist ja tsiteerida oma allikaid. RAG hoiab teadmised ajakohasena ilma ümbertreenimiseta, piirab vastused kinnitatud sisuga ning võimaldab tsiteerimist ja verifitseerimist. Investeerige otsingu kvaliteeti: tükeldage dokumendid mõistlikult, valige oma valdkonnale sobivad [lõimingud](https://en.wikipedia.org/wiki/Word_embedding) (arvulised vektoresitused, mis paigutavad sarnased tähendused lähestikku) ja kontrollige, kas otsitud lõigud sisaldavad tegelikult vastust, sest sujuv vastus, mis on ehitatud valele lõigule, on hullem kui vastust mitte olla. Ja kui midagi asjakohast ei leita, laske süsteemil seda öelda, mitte sisu leiutada.

### Ehitage agendid ja tööriistakasutus vaoshoituse ga

LLM-id saavad kutsuda tööriistu (otsing, andmebaasid, kalkulaatorid, sisemised API-d) ja neid saab komponeerida agentideks, mis planeerivad ja tegutsevad mitmes sammus. See lisab päris võimekust, kuid ka korrutab riski: iga tööriist on veel üks viis, kuidas vale või manipuleeritud mudel saab kahju tekitada. Määratlege tööriistad täpsete skeemidega, valideerige iga argument, rakendage vähimaid õigusi ning nõudke kinnitust või inimese heakskiitu tagajärgedega tegevuste jaoks, nagu suhtluse saatmine või raha liigutamine. Hoidke agendi tsüklid piiratud, jälgitavad ja katkestatavad. Alustage tihedalt piiritletud ühe otstarbega tööriistadega, enne kui haarate lahtise autonoomia järele.

### Lisage kaitsepiirded ja valideerige väljundeid

Mähkige mudel kaitsekihtidesse. Sissetulekul filtreerige ja tuvastage viiba süstimist, eriti kui usaldamatu sisu (veebilehed, kasutajadokumendid) siseneb konteksti. Väljaminekul valideerige struktuuri skeemi vastu, kontrollige väiteid allikate vastu, filtreerige ohtlikku või mittevastavat sisu ning lükake tagasi või proovige uuesti, kui valideerimine ebaõnnestub. Struktureeritud väljundite jaoks parsige ja verifitseerige, mitte usaldage mudeli vormindust. Ärge iial laske toorel mudeli väljundil käivitada pöördumatuid tegevusi ilma valideerimiseta. Käsitlege hallutsinatsioonide leevendamist süsteemi omadusena, mille saavutate põhjendamise, tsiteerimise, valideerimise ja inimülevaatuse kaudu, mitte millegina, mida mudel ise haldab.

### Hinnake võrguühenduseta, võrgus ja inimestega

Ehitage hindamiskomplekt representatiivsetest sisenditest teadaolevalt heade või rubriigi järgi hinnatud väljunditega ja käitage seda iga viiba või mudeli muutuse korral (võrguühenduseta hindamine). Mõõtke päris käitumist tootmises mõõdikutega nagu ülesande edukus, eskalatsioonimäär ja kasutajate tagasiside (võrgus hindamine). Subjektiivse kvaliteedi jaoks kasutage inimülevaatajaid ja ettevaatlikult mudelipõhist hindamist. Hindamine on turvavõrk, mis laseb teil viipasid ja mudeleid enesekindlalt muuta. Ilma selleta lendate pimesi.

## Kompromissid: plussid ja miinused

| Valik | Plussid | Miinused | Parim, kui |
|---|---|---|---|
| Puhas viipamine | Lihtne, kiire, odav muuta | Piiratud põhjendamine, võib hallutsineerida | Laiad ülesanded, madalad panused |
| RAG | Ajakohane, põhjendatud, tsiteeritav | Otsingut on raske õigeks saada | Teadmistemahukad, faktilised ülesanded |
| Agendid tööriistadega | Võimsad, saavad tegutseda | Suurem ründepind, raskem kontrollida | Hästi piiritletud automatiseerimine kaitsepiiretega |
| Suurem, tugevam mudel | Parem kvaliteet ja arutlus | Kõrgem kulu ja viivitus | Keerukad või kõrge panusega ülesanded |
| Väiksem, odavam mudel | Kiire ja odav | Nõrgem rasketel ülesannetel | Suur maht, lihtsad ülesanded |

Põhipinge on võimekus versus kontroll ja kulu. Rohkem autonoomiat ja suuremad mudelid annavad rohkem väärtust, kuid nõuavad rohkem kaitsepiirdeid, rohkem hindamist ja rohkem raha. Põhjendamine RAG-iga parandab usaldusväärsust otsinguinseneeria hinnaga. Õige tasakaal sõltub panustest: kõrge panusega rakendused kaldu põhjendamise, valideerimise ja inimjärelevalve poole, isegi kui see maksab rohkem.

## Küsimused meeskonnaga arutamiseks

1. **Millise täpsuse ja põhjendatuse lati peab LLM-funktsioon ületama, enne kui see avalikkuse ette jõuab, ja kes kinnitab?** Sujuv vastus, mis tsiteerib vale allikat või leiutab poliitika, on hullem kui vastust mitte olla ja valitsuses on fabritseeritud tsitaat õiguslik intsident, mitte viga. Suure meeskonna jaoks hoiab selgesõnaline lati ära, et iga rühm seaks oma privaatse läve tunde järgi. Tooge oma definitsioon „piisavalt põhjendatud“: kas iga väide peab jälgima otsitud verifitseeritud allikani, kas süsteem peab keelduma, kui otsing tuleb tühjalt, ja mida teie vastasseisu hindamiskomplekt tegelikult katab. Signaal, mida jälgida, on, kas keegi saab praegu viiba muudatuse otse kasutajateni tarnida ilma regressioonikäiguta. Kui panused on õiguslikud või ohutusega seotud, peaks vastus suunama kõige kõrgema riskiga väljundid enne väljastamist inimülevaataja kaudu, kellel on päris volitus.

2. **Millised meie LLM-funktsioonid on salaja agendid ja kas igale tööriistale on antud vähimad õigused ja inimväravad pöördumatutele tegevustele?** Iga funktsioon, mis laseb mudelil tööriistu kutsuda või mitmes sammus tegutseda, on ületanud agendi territooriumi ja iga tööriist on veel üks viis, kuidas vale või manipuleeritud mudel kahju teeb. Ettevõtete jaoks, kes ühendavad LLM-e sisemiste API-dega, toob see küsimus esile riski, mida „lihtsa assistendi“ silt peidab. Tooge inventuur igast tööriistast, mida mudel võib kutsuda, selle argumentide valideerimine, selle õiguste ulatus ning millised tegevused (suhtluse saatmine, raha liigutamine, kirjete muutmine) nõuavad kinnitust. Arutage, kas agendi tsüklid on piiratud, jälgitavad ja katkestatavad. Vastus peaks karmistama ulatusi ja lisama inimheakskiidu väravaid kõikjal, kus tagajärgedega või pöördumatu tegevus on praegu ilma selleta kättesaadav.

3. **Kuidas me teaksime ühe päeva jooksul, et meie otsingu kvaliteet on langenud, arvestades, et vale lõigule ehitatud enesekindel vastus näeb hea välja?** RAG teeb vastused usaldusväärseks ainult siis, kui otsing tegelikult toob esile lõigu, mis vastust sisaldab, ja otsing mädaneb vaikselt, kui dokumendid muutuvad, tükid aeguvad või lõimingud triivivad teie valdkonnast. Kuna mudel kirjutab ikka sujuvalt halva konteksti peal, ei pruugi kasutajad kurta, kuni usaldus on juba kadunud. Tooge oma praegused otsingu viivituse ja saagise mõõdud, kuidas kontrollite, kas otsitud lõigud sisaldavad tõesti vastust, ja kuidas indeksi värskus dokumentide muutustega sammu peab. Kõrge panusega või avalike juurutuste jaoks arutage otsitud allikate logimist auditi jaoks, et saaksite halva vastuse jälgida tema halva lõiguni. Kui teil pole otsingu hindamist üldse, põhjendate usu peale.

4. **Kas käsitleme viipasid, konteksti ja hindamiskomplekte versioonitud ülevaadatud artefaktidena või stringidena, mis on laiali märkmikutes ja vestluslogides?** Kui viiped hajuvad üle meeskondade versioonimata ja dubleeritult, ei jõua parandus ühes kohas iial teistesse ja keegi ei saa reprodutseerida, mida süsteemilt eelmisel kvartalil paluti teha. Suure meeskonna jaoks on jagatud viibaregister ja regressioonikomplekt, mis jookseb iga muudatuse korral, see, mis laseb teil mudelit vahetada või juhist muuta ilma vaikselt funktsiooni katki tegemata kahe meeskonna kaugusel. Konkureeriv tõmme on kiirus: insenerid itereerivad kiiremini, kui kleebivad viiba ja tarnivad, seega leppige kokku, kus asub piir kiirete eksperimentide ja kõige vahel, mis puudutab kasutajaid. Tooge, kus teie viiped tegelikult täna elavad, kas hindamiskomplekt väravdab muudatusi ja kuidas versioonite otsingukorpust viiba kõrval. Ettevõtte ja valitsuse keskkondades lisage auditinõue: teil võib tekkida vajadus näidata täpselt, milline viip ja millised allikad tootsid antud väljundi kuid hiljem, ning viip, mida te ei saa rekonstrueerida, on kirje, mida te ei saa kaitsta.

5. **Kuidas kontrollime mahu kasvades järeldamiskulu kvaliteeti vaikselt halvendamata ja kes omab mudeli valiku otsust?** LLM-funktsioonide omamise kogukulu domineerib kutse kohta järeldamine ning kulud, mis näivad pilootprojektis tühised, liituvad tootmismastaabis kiiresti, ahvatledes meeskondi vaikselt nõrgemale mudelile üle minema ja lootma, et keegi kvaliteedi libisemist ei märka. Suure organisatsiooni jaoks toodab meeskondadel mudelite ja kululäved tunde järgi valida laskmine nii üllatusarveid kui ka ebajärjekindlat kvaliteeti. Tõeline kompromiss on võimekus versus kulu ja viivitus: suurem mudel arutleb rasketel ülesannetel paremini, väiksem on lihtsatel odavam ja kiirem ning vahemällu salvestamine, marsruutimine ja otsingu ulatus liigutavad kõik numbrit. Tooge kulu lahendatud ülesande kohta, kvaliteet mudelitasandi kaupa teie hindamiskomplektil ja kus viiba või konteksti paisumine tõstab tokenikulu. Ettevõtte ja valitsuse eelarvestamises nimetage, kes kinnitab mudeli valiku ja kulude lae, sest kuluread, mida keegi ei oma, on see, mida keegi ei kontrolli, kui liiklus kolmekordistub.

6. **Millised tundlikud andmed võivad mudelini jõuda, kuhu need andmed lähevad ja kas saame tõendada, et need jäid piiridesse?** Iga viip, otsitud dokument ja tööriista tulemus võib kanda isiku- või konfidentsiaalseid andmeid mudelisse ja majutatud pakkuja puhul teie perimeetrist välja ning leke siin on õiguslik või ohutusintsident, mitte defektipilet. Suure meeskonna jaoks, kes ühendab LLM-e sisemiste süsteemidega, peidab risk end torustikus: otsingukorpus, mis sisaldab kirjeid, mida antud kasutaja ei tohiks iial näha, või logid, mis jäädvustavad toorsisendeid. Pinge on võimekus versus kokkupuude, sest redigeerimine ja range ulatuse piiramine võivad nüristada funktsiooni, mida te ehitate. Tooge andmevoogude kaart sellest, mis konteksti siseneb, pakkuja säilitamise ja treenimise tingimused ning kuidas redigeerite, piirate ja logite tundlikke välju. Reguleeritud ja avalikes keskkondades siduge see andmete asukoha reeglite, kirjete säilitamise kohustuste ja lepinguliste piirangutega selle kohta, kuidas tarnija võib teie andmeid kasutada, sest järelevalve, mida te tõendada ei saa, on järelevalve, mida teil ei ole.

## Sektori vaade

**Idufirma.** Tarnige üks kitsas LLM-funktsioon, mis puudutab teie põhiväärtust, ehitatud majutatud mudelile otsinguga üle teie enda sisu, ja hoidke viiped gitis õhukese liidese taga, et saaksite pakkujaid vahetada. Käitage enne iga muudatust väikest hindamisfaili päris küsimustest, filtreerige kleebitud kasutajatekst viiba süstimise nüristamiseks ja piirake kuist kulutust rangelt. Seiske vastu agentidele ja ise majutamisele: piiramatu tööriistakutsumise tsükkel, mida te juhtida ei suuda, on kohustus, mitte demo.

**Väikeettevõte.** Teil tõenäoliselt pole masinõppespetsialisti, seega ostke LLM-funktsioone, mis on manustatud tööriistadesse, mida te juba kasutate, mitte ehitust mehitades. Raamistage risk lihtsa küsimusena: kus maksaks enesekindel vale vastus teile kliendi ja kes kontrollib väljundit enne väljaminekut. Eelistage tarnijaid, kes näitavad oma allikaid, lasevad teil hoida inimest tsüklis ja teevad tehisintellekti lihtsalt välja lülitatavaks, kui see halvasti käitub.

**Suurettevõte.** Probleem on mastaap üle paljude meeskondade: avaldage jagatud mustrid RAG-i, kaitsepiirete ja tööriistaskeemide jaoks, pluss ühine hindamisraamistik ja viibaregister, et iga rühm lõpetaks samade rikkerežiimide uuesti avastamise. Eelarvestage järeldamiskulu ja inimülevaatus selgesõnaliselt, standardiseerige liidesekiht, et mudelid püsiksid vahetatavad, ning valitsege agente tsentraalselt vähimate õiguste, piiratud tsüklite ja auditilogimisega. Hallake LLM-funktsioone portfellina mõõdikute ja tapmiskriteeriumidega, mitte pilootprojektide hajutusena.

**Riigisektor.** Läbipaistvus, hankereeglid ja vastutus kujundavad iga valiku. Põhjendage rangelt kinnitatud allikates tsitaatidega, keelduge, kui otsing tuleb tühjalt, ja keelake mudelil õigust väita, mida see tsiteerida ei saa. Hoidke vastutav ametnik tagajärgedega väljundeid üle vaatamas, logige sisendeid ja otsitud allikaid auditi jaoks, käitage enne iga väljalaset vastasseisu hindamiskomplekti ning nõudke lepingus mudeli piirangute ja andmekäsitluse tingimuste avalikustamist.

## Näited

**Idufirma.** Kolme inimesega arendajatööriistade idufirma lisas vestlusabilise üle oma dokumentatsiooni, et kasutajad lõpetaksid põhiküsimuste e-postitamise. See kasutas RAG-i, et iga vastus tsiteeriks konkreetset dokumendilehte, juhendas mudelit ütlema „ma pole kindel, siin on, kellelt küsida“, kui otsing tuli tühjalt, ja hoidis oma viipasid gitis. Enne iga muudatust käitas see viipasid väikese faili päris kasutajaküsimuste vastu regressioonide tabamiseks ja filtreeris kasutajate kleebitud teksti viiba süstimise nüristamiseks. Abiline käsitles tavaküsimusi ja andis ülejäänud vaikselt edasi asutajate jagatud postkasti.

**Suurettevõte.** Tarkvarafirma ehitas sisemise tugiassistendi üle oma tootedokumentatsiooni. See kasutas [RAG-i](https://en.wikipedia.org/wiki/Retrieval-augmented_generation), et vastused tsiteeriksid konkreetseid dokumendilehti, käskis mudelil öelda „ma ei tea“, kui otsing ebaõnnestus, ja verifitseeris, et iga tsiteeritud allikas tegelikult eksisteeris. Viiped olid versioonihalduses ja neid testiti iga muudatuse korral päris tugiküsimuste komplekti vastu. Assistent hajutas rutiinseid pileteid ja eskaleeris kõik madala kindlusega inimagentidele, samal ajal kui võrgus mõõdikud jälgisid lahendus- ja parandusmäärasid.

**Riigisektor.** Avalik asutus juurutas LLM-assistendi, et aidata töötajatel koostada vastuseid kodanike päringutele. Põhjendamine oli range: mudel võis koostada vastuseid ainult kinnitatud juhistest tsitaatidega ja sellel oli keelatud väita poliitikat, mida otsitud allikates ei olnud. Vastutav ametnik vaatas iga kavandi üle enne selle väljasaatmist. Sisendite filtreerimine kaitses viiba süstimise eest kodanike esitatud dokumentidest, väljundeid logiti auditi jaoks ja vastasseisu ning äärejuhtumite päringute hindamiskomplekt jooksis enne iga väljalaset, et kinnitada, et süsteem keeldus õiguse üle spekuleerimast.

## Ärikaalutlused: motivatsioon, ROI ja TCO

LLM-rakendused toovad ROI-d, automatiseerides keeleraskeid töid: küsimustele vastamist, dokumentide kokkuvõtet, sisu kavandamist ja struktuuri ekstraheerimist struktureerimata tekstist. Väärtus ilmneb hajutatud piletitena, kiirema kavandamisena, vähema käsitsi ülevaatusena ja uute iseteenindusvõimekustena. Kuna sageli puudub treeningusamm, on esimese väärtuseni jõudmise aeg lühike, mis on suur tõmbenumber.

Omamise kogukulu seevastu domineerivad jooksev järeldamiskulu, otsingutaristu, hindamistorustikud, kaitsepiirete süsteemid ja inimülevaatus. Kutse kohta kulud liituvad mastaabis kiiresti ja jälgimata rakendus võib triivida ohtlikku või kallisse käitumisse. Mitte-omaksvõtmise kulu on teenuse kvaliteedi ja töötajate tootlikkuse mahajäämus. Hooletu omaksvõtmise kulu on avalik hallutsinatsiooniintsident või andmeleke. Esitage juhtkonnale juhtum, sidudes konkreetse tootlikkuse sihi konkreetse ohutuse ja hindamise plaaniga ning eelarvestades kaitsepiirded ja inimjärelevalve, mis hoiavad väärtuse vastupidavana.

## Antimustrid ja lõksud

- **Sujuva väljundi usaldamine.** Enesekindla hästi kirjutatud teksti ajamine segi õige tekstiga.
- **RAG ilma otsingu hindamiseta.** Eeldus, et otsing töötab, ja iial kontrollimata, kas see toob esile õiged lõigud.
- **Viiba süstimise pimedus.** Usaldamatu sisu etteandmine viipadesse ilma kaitseta.
- **Piiramatud agendid.** Agentidel tagajärgedega tegevuste lubamine ilma piiride või inimese heakskiiduta.
- **Hindamisraamistikku pole.** Viipade ja mudelite muutmine tunde järgi, ilma regressioonitestimiseta.
- **Viipade hajumine.** Viiped hajutatud, versioonimata ja dubleeritud üle meeskondade.
- **Ületautomatiseerimine.** Inimeste eemaldamine otsustest, mis kannavad õiguslikku või ohutuse kaalu.

## Küpsusmudel

1. **Algatamine.** Ad hoc viipamine isoleeritud projektides; põhjendamist, kaitsepiirdeid ega hindamist pole; viiped elavad seal, kuhu keegi need kleepis, ja hallutsinatsioonid avastatakse tootmises.
2. **Arendamine.** Mõned meeskonnad lisavad RAG-i ja viibaversioonimise, põhilise väljundite valideerimise ja väikese käsitsi hindamiskomplekti, kuid praktikad varieeruvad meeskonniti ja toetuvad üksikutele eestvedajatele, mitte jagatud ootusele.
3. **Standardimine.** Dokumenteeritud mustrid RAG-i, kaitsepiirete, tööriistaskeemide ja viibaversioonimise jaoks on jõustatud organisatsiooni ulatuses; automatiseeritud võrguühenduseta hindamine jookseb iga viiba või mudeli muutuse korral; kõrge panusega vood kannavad võrgus mõõdikuid ja inimülevaatust.
4. **Juhtimine.** Portfelli mõõdetakse lähtetasemete vastu: otsingu saagist, hallutsinatsiooni- ja keeldumismäärasid, viiba süstimise kaitse katvust, kutse kohta kulu ja viivitust ning eskalatsiooni- ja parandusmäärasid jälgitakse armatuurlaudadel; väljalaskevärawad ja tapmiskriteeriumid käivituvad tõendite, mitte arvamuse põhjal ning regressioonikäik blokeerib iga muudatuse, mis liigutab mõõdikut valesti.
5. **Orkestreerimine.** Pidev võrguühenduseta ja võrgus hindamine on seotud ärituludega; viiba süstimise kaitsed, agendid ja põhjendamine on valitsetud ja jälgitavad; organisatsioon pensionib, häälestab ja piiritleb rutiinselt LLM-funktsioone ümber ning vahetab mudeleid, kui kvaliteet, kulu ja risk nihkuvad.

## Arutelumõtted

- Kuidas otsustada, millised väljundid nõuavad enne kasutamist inimülevaatust?
- Milline on teie standard „piisavalt põhjendatud“ enne, kui vastust saab kasutajatele näidata?
- Kuidas kaitsta end viiba süstimise vastu, kui usaldamatu sisu peab konteksti sisenema?
- Millal on agent oma lisatud riski väärt versus lihtsam ühe kutsega kavand?
- Kuidas hinnata subjektiivset kvaliteeti mastaabis, toetumata liigselt mudelipõhisele hindamisele?
- Kuidas hoida viipasid hooldatavana ja järjepidevana üle paljude meeskondade?

## Põhijäreldused

- Töökindlus tuleb mudeli ümber olevast inseneeriast: kontekst, põhjendamine, kaitsepiirded ja hindamine.
- RAG põhjendab vastused usaldusväärsetes allikates ja võimaldab tsiteerimist ning verifitseerimist.
- Käsitlege mudelit usaldamatu komponendina; valideerige väljundeid ja piirake tööriistakasutust.
- Andke agentidele vähimad õigused, piiratud tsüklid ja inimese heakskiit tagajärgedega tegevuste jaoks.
- Hinnake pidevalt võrguühenduseta, võrgus ja inimestega; see teeb muutuse ohutuks.

## Viited ja lisalugemine

- Patrick Lewis jt, *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*.
- Jason Wei jt, *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*.
- OWASP Foundation, *OWASP Top 10 for Large Language Model Applications*.
- Chip Huyen, *AI Engineering: Building Applications with Foundation Models*.
- Anthropic, *Building Effective Agents* (inseneeriajuhised).
- Louis-François Bouchard ja Louie Peters, *Building LLMs for Production*.
