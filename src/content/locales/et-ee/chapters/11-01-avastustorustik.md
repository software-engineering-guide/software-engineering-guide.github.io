# 11.1 Avastustorustik

## Ülevaade ja motivatsioon

Avastustorustik on töövoog, mis otsustab, **mida ehitada ja miks**, ning määratleb, **milline näeb välja edu**, enne tarnet ja sellega kõrvuti. Kui tarnetorustik (peatükk 11.2) muudab valideeritud ideed töötavaks tarkvaraks, siis avastustorustik muudab probleemid, tõendid ja strateegia prioriseeritud, testitavaks kavandatud tulemuste hulgaks. Tänapäevases praktikas jooksevad need kaks pidevalt ja paralleelselt, mida sageli nimetatakse *kahe rajaga* arenduseks, mitte järjestikuste faasidena. Avastus toidab tarnet pidevalt valmis varuga riskivabastatud, hästi raamistatud tööst ja tarne söödab päris maailma tulemusandmed tagasi avastusse.

Suurte meeskondade jaoks on nõrk avastustorustik tarkvara kõige kallim rikkerežiim. Meeskond suurepärase tarne ja halva avastusega ehitab valesti asja tõhusalt: see tarnib kiiresti, täidab oma kiirusesihte ja ikkagi ei liiguta ühtegi ärimõõdikut. Kulu on inseneeria töölaudadel nähtamatu ja bilansis tohutu. Avastustorustik on see, kuidas te selle kulu nähtavaks teete: see sunnib eesmärgid olema selged, mõõdetavad ja ümberlükatavad enne, kui suuri investeeringuid pühendate.

Ettevõtte ja valitsuse kontekstid tõstavad panuseid. Ettevõtted koordineerivad kümneid meeskondi jagatud strateegia vastu, seega valesti joondatud kohalikud eesmärgid liituvad raisatud portfellideks. Valitsusprogrammid pühendavad mitmeaastast avalikku rahastust seadusega kehtestatud mandaatide vastu, kus „me ehitasime selle, mida leping ütles“ ei ole kaitse, kui tulemus (teenindatud kodanikud, vähendatud ooteajad, ennetatud pettus) iial ei realiseeru. Distsiplineeritud avastustorustik, mis on väljendatud eesmärkide, mõõdikute ja selgesõnaliste kvaliteedinõuete kaudu, on see, kuidas mõlemad hoiavad oma kavatsuse auditeeritavana.

## Põhiprintsiibid

- **Tulemused väljundite asemel.** Mõõtke muutust, mille kasutajatele ja ärile loote, mitte funktsioone, mida tarnite.
- **Tehke kavatsus selgeks ja mõõdetavaks.** Eesmärk, mida te mõõta ei saa, on arvamus, mida te hallata ei saa.
- **Vähendage riski enne ehitamist.** Odavaim eksperiment võidab kõige kindlama arvamuse.
- **Avastus ja tarne jooksevad pidevalt paralleelselt**, mitte järjestikuste väravatena.
- **Kvaliteediatribuudid on nõuded, mitte tagantjärele mõtted.** Usaldusväärsus, turve ja juurdepääsetavus avastatakse ja spetsifitseeritakse, mitte ei loodeta.
- **Joondus võidab kohaliku optimeerimise.** Pesastatud eesmärgid ühendavad meeskonna töö strateegiaga.
- **Sulgege tsükkel.** Tarnitud tulemused on tõendid, mis sisenevad uuesti avastusse.

## Soovitused

### Raamistage suund OKR-idega

Kasutage **[eesmärke ja võtmetulemusi](https://en.wikipedia.org/wiki/OKR) (OKR)**, et ühendada strateegia meeskonna täitmisega. *Eesmärk* on kvalitatiivne, inspireeriv soovitud lõppseisundi avaldus („Tehke esmakordne sisseelamine vaevatuks“). *Võtmetulemused* on väike arv (tavaliselt 2–4) mõõdetavaid tulemusi, mis tõestavad, et eesmärki täidetakse („Suurendage 7-päevast aktiveerimist 40%-lt 60%-le“; „Vähendage sisseelamise tugipileteid 30% võrra“). Võtmetulemused väljendavad **tulemusi**, mitte ülesandeid: „tarni uus viisard“ on ülesanne, mis esineb tulemusena.

Kaskadeerige OKR-e *joonduse*, mitte dikteerimise kaudu: juhtkond seab väikese arvu ettevõtte eesmärke; meeskonnad pakuvad võtmetulemusi ja oma eesmärke, mis nendeni tõusevad. Seadke need regulaarsel tempol (tavaliselt kvartaalselt aastase raamistikuga), vaadake tsükli keskel üle ja hinnake lõpus ausalt. Hoidke need eraldi tulemushindamistest: OKR-id, mida hinnatakse hüvitise jaoks, muutuvad kiiresti allapoole seatuks. Vt peatükki 10.1, kuidas OKR-id seostuvad portfelli- ja programmijuhtimisega.

### Jälgige tervist KPI-dega

Eristage **[võtmetulemusnäitajad](https://en.wikipedia.org/wiki/Performance_indicator) (KPI)** OKR-idest. OKR-id kirjeldavad *muutust*, mida soovite sellel perioodil; KPI-d kirjeldavad *jooksvat tervist*, mida peate säilitama, olenemata sellest, mida muudate (tööaeg, konversioonimäär, kulu tehingu kohta, klientide rahulolu). Mõõdik võib olla mõlemat (KPI, mida aktiivselt liigutada püüate, muutub võtmetulemuseks), kuid enamik KPI-sid on kaitsepiirded, mida jälgite, mitte sihid, mille poole sprindite.

Klassifitseerige iga oluline mõõdik **juhtivaks** (ennustav ja kohe tegutsemiskõlblik, nagu prooviperioodi registreerumised) või **järgnevaks** (kinnitav ja aeglane, nagu aastatulu). Avastus toetub juhtivatele indikaatoritele, et suunata enne, kui järgnevad kinnitavad. Hoiduge edevusmõõdikutest, mis tõusevad usaldusväärselt, kuid ei ennusta midagi (toored lehevaatamised, registreeritud kasutajaid kokku); eelistage suhte- ja kohortmõõdikuid, mis manipuleerimisele vastu peavad. Vt peatükke 7.3 ja 7.4 nende mõõtmiste taga oleva analüütika ja eksperimenteerimise masinavärgi kohta.

### Spetsifitseerige süsteemi kvaliteediatribuudid selgesõnaliselt

Funktsionaalsed nõuded ütlevad, mida süsteem teeb. **Süsteemi kvaliteediatribuudid** („-vused“: usaldusväärsus, jõudlus, skaleeritavus, turve, juurdepääsetavus, hooldatavus, käitatavus) ütlevad, kui hästi see seda tegema peab. Need on rutiinselt alaavastatud: kõik eeldavad neid, keegi ei spetsifitseeri neid ja need ilmuvad tootmisintsidentidena. Käsitlege neid avastuse esmajärgu väljundina. Tuvastage iga algatuse **arhitektuuriliselt olulised nõuded** (kvaliteedinõudmised, mis arhitektuuri oluliselt kujundavad). Kvantifitseerige need („p99 latentsus alla 200 ms 10× praeguse koormuse juures“; „WCAG (Web Content Accessibility Guidelines) 2.2 AA“; „taastamisaja eesmärk 15 minutit“). Ja kus saate, kodeerige need automatiseeritud **sobivusfunktsioonidena** (täidetavad kontrollid, mis kvaliteediatribuuti pidevalt kontrollivad), mida tarnetorustik saab kontrollida. See on peatüki 3.1 (arhitektuuri alused) ja peatüki 3.5 (skaleeritavus, jõudlus, vastupidavus) avastuse poole täiend.

### Tehke iga eesmärk SMART

Olgu tegemist võtmetulemuse, vastuvõtukriteeriumi või kvaliteedisihiga, rakendage **[SMART](https://en.wikipedia.org/wiki/SMART_criteria)** testi:

- **Spetsiifiline (Specific):** nimetab üht selget, üheselt mõistetavat tulemust.
- **Mõõdetav (Measurable):** omab mõõdikut ja tõeallikat.
- **Saavutatav (Achievable):** on realistlik piirangute ja tõendite arvestades.
- **Asjakohane (Relevant):** tõuseb kõrgema eesmärgini ja kasutajaväärtuseni.
- **Tähtajaline (Time-bound):** omab tähtaega või ülevaatuse kuupäeva.

„Parandage jõudlust“ ebaõnnestub igas tähes. „Vähendage mobiilikasutajate mediaanmaksmisaega 8 sekundilt 3 sekundile kolmanda kvartali lõpuks, mõõdetuna päris kasutaja jälgimisega“ läbib kõik viis. SMART kriteeriumid muudavad ebamäärase ambitsiooni ümberlükatavaks väiteks, mida avastus saab testida ja tarne kontrollida.

### Käitage pidevat, tõenditel põhinevat avastust

Struktureerige avastus korratava torustikuna, mitte ühekordse faasina:

1. **Taju.** Koguge signaale: kasutajauuring, tugiandmed, analüütika, turu- ja vastavussisendid.
2. **Raamista.** Kaardistage võimalused (*võimaluste-lahenduste puu* ühendab soovitud tulemuse kasutajate vajaduste ja kandidaatlahendustega, mis seda liigutada võiksid).
3. **Püstitage hüpotees.** Sõnastage eeldused ümberlükatavate väidetena: „Me usume, et [muudatus] põhjustab [tulemuse] [segmendile] ja me teame, kui [mõõdik] liigub.“
4. **Eksperimenteerige.** Valideerige kõige riskantsemaid eeldusi odavaima testiga: intervjuud, prototüübid, võlts-ukse testid (veel ehitamata funktsiooni reklaamimine päris nõudluse mõõtmiseks), [A/B eksperimendid](https://en.wikipedia.org/wiki/A/B_testing) (kahe variandi randomiseeritud võrdlused, peatükk 7.4).
5. **Otsustage.** Jätkake, pöörake või loobuge ning andke ellujääjad tarne mahajäämusse nende SMART edukriteeriumid lisatud.

Avastustorustiku väljund ei ole funktsioonide nimekiri; see on voog *valideeritud, mõõdetavaid panuseid*, mis on tarneks valmis.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| **Tulemustepõhised eesmärgid (OKR-id)** | Joondab meeskonnad mõjule; annab autonoomia *kuidas* osas | Raske hästi kirjutada; ahvatlev täita ülesannetega; müra omistamisel |
| **Väljundi-/funktsiooniteekaardid** | Ennustatavad, lihtne edastada ja lepingustada | Premeerivad tarnimist mõju asemel; peidavad vale-asja riski |
| **Raske ettemaksu avastus** | Vähendab ehitusraiskamist; tugevad nõuded | Aeglustab algust; analüüsihalvatuse risk; eeldused ikka testimata |
| **Pidev kahe rajaga avastus** | Vähendab riski pidevalt; kiire tagasiside | Nõuab uuringuvõimekust ja distsipliini; raskem ajastada |
| **Selgesõnalised kvaliteediatribuudid SMART sihtidena** | Väldib „-vuste“ üllatusi; auditeeritav | Kvantifitseerimise pingutus; võib varajast uurimist üle piirata |

Keskne pinge on **kohustus versus õppimine**. Ettevõtted ja eriti valitsused vajavad sageli kindlaid kohustusi eelarvestamiseks ja lepinguteks, mis tõmbab väljunditeekaartide poole. Head tulemused vajavad ruumi õppimiseks, mis tõmbab OKR-ide ja eksperimentide poole. Lahendage see nii: kohustuge *probleemidele ja tulemustele* kindlalt ja hoidke *lahendusi* lõdvalt.

## Küsimused meeskonnaga arutamiseks

1. **Kes teie meeskonnas tegelikult avastust omab ja kas neil on võimekus seda pidevalt käitada, mitte ühekordse sprindina?** Kahe rajaga arendus töötab ainult siis, kui keegi hoiab avastusrada avatuna igal nädalal, mitte ainult kvartali alguses. Suures organisatsioonis ei ole avastusel sageli pühendatud omanikku, seega variseb see kokku kellegi peale, kellel on vaba aega, mis on keegi, ja meeskond vaikimisi läheb ehitama. Tooge tõendeid: lugege, mitu teie viimasest kümnest funktsioonist läbisid dokumenteeritud hüpoteesi ja odava testi enne ehitust versus otse mahajäämusse. Ettevõtte ja valitsuse keskkonnas, kus üks valesti joondatud algatus võib raisata mitu meeskonnakvartalit, nimetage tooteomanik või trio (toode, disain, inseneeria), kes vastutab taju-raamista-püstita hüpotees-eksperimenteeri-otsusta tsükli eest. Kui keegi seda ei oma, mehitage see enne, kui millegi muu üle vaidlete.

2. **Millistel teie praegustel algatustel on arhitektuuriliselt olulised nõuded, mida te pole iial kvantifitseerinud, ja kas saaksite mõne kodeerida sobivusfunktsioonidena?** „-vused“ (usaldusväärsus, jõudlus, turve, juurdepääsetavus) eeldatakse ja seejärel ilmuvad tootmisintsidentidena. Käige läbi iga aktiivne algatus, küsige, millised kvaliteediatribuudid arhitektuuri oluliselt kujundavad, ja kontrollige, kas igaühel on number ja tõeallikas: „p99 alla 200 ms 10x koormuse juures“, „WCAG 2.2 AA“, „taastamisaja eesmärk 15 minutit“. Ettevõtte ja valitsuse jaoks loovad kvantifitseerimata juurdepääsetavuse või turbenõuded otsese õigusliku ja auditi ekspositsiooni. Signaal, mida tuua, on teie kolm viimast intsidenti: mitu neist jälgiti tagasi kvaliteediatribuudini, mida keegi ei spetsifitseerinud? Kus saate sihi muuta automatiseeritud sobivusfunktsiooniks, mida tarnetorustik kontrollib, tehke seda, sest spetsifitseeritud, kuid jõustamata siht triivib.

3. **Kui te viimati lahendusele kohustusite, kas testisite kõige riskantsemat eeldust esmalt või kõige lihtsamat?** Meeskonnad valideerivad usaldusväärselt eeldust, millega nad on kõige mugavamad, ja jätavad vahele selle, mis idee tegelikult tapaks. Loetlege iga algatuse eeldused (soovitavus, elujõulisus, teostatavus) ja järjestage need „kui surnud on see idee, kui me siin eksime“ järgi, seejärel sihtige odavaim test selle nimekirja tippu. See loeb skaalal, sest kindel, vanem meeskond võib pühendada kvartali inseneeriat testimata uskumusele ja kulu jääb nähtamatuks kuni käivituseni. Tooge artefakt: teie viimane hüpotees, mis on sõnastatud kui „Me usume, et [muudatus] põhjustab [tulemuse] [segmendile], mõõdetuna [mõõdikuga]“, ja küsige, kas testisite seda või lihtsalt ehitasite. Kui te ei oska nimetada kõige riskantsemat eeldust, ei ole te valmis ehitusvõimekust pühendama.

4. **Mitu teie võtmetulemust on tõelised tulemused ja mitu on ülesanded või tarnekuupäevad tulemuse riietes?** Kõige levinum rike tulemustepõhises planeerimises on võtmetulemuste täitmine tööga, mida te juba plaanisite teha („käivita uus viisard“), selle muutuse asemel, mida see töö peaks põhjustama („tõsta 7-päevast aktiveerimist 40%-lt 60%-le“). Skaalal õõnestab see vaikselt kogu mõtet: kümned meeskonnad raporteerivad rohelist, samal ajal kui ükski ärimõõdik ei liigu, sest kõik hindasid end tarnimise järgi. Konkureeriv tõmme on päris, väljunditeekaarte on lihtsam edastada, lepingustada ja prognoosida, mis on täpselt see, miks need tagasi hiilivad. Tooge oma praegune OKR-komplekt ja märkige iga võtmetulemus tulemuseks või väljundiks, seejärel kontrollige, kas OKR-ide hindamine on põimunud hüvitisega, sest palgaga seotud tulemused saavad kiiresti allapoole seatud. Ettevõtte ja valitsuse portfellide jaoks, kus rahastus on pühendatud väljendatud eesmärkide vastu, on väljundite teekaart ilma tulemusmõõdikuta auditi leid, mis ootab tulekut; nõudke, et iga algatus kohustuks probleemile ja mõõdetavale tulemusele kindlalt, hoides lahendust lõdvalt.

5. **Millised teie KPI-d jätkaksid tõusmist isegi siis, kui toode läheks halvemaks, ja millised kaitsepiirded kaitsevad mõõdikuid, mida aktiivselt liigutada püüate?** Iga mõõdik, mille sihiks tõstate, kutsub esile [Goodharti seaduse](https://en.wikipedia.org/wiki/Goodhart%27s_law): kui mõõt muutub eesmärgiks, optimeerivad inimesed mõõtu, mitte seda, mida see pidi esindama. Edevusmõõdikud (toored lehevaatamised, kumulatiivsed registreeritud kasutajad) tõusevad usaldusväärselt ja ei ennusta midagi, samal ajal kui üht võtmetulemust, mida taga aetakse ilma kaitsepiireteta, saab täita millegi halvendamisega, mida te iial ei nimetanud. Pinge on, et juhtivad indikaatorid lasevad teil varakult suunata, kuid on mürarikkad ja manipuleeritavad, samal ajal kui järgnevad indikaatorid on usaldusväärsed, kuid kinnitavad liiga hilja, et tegutseda. Tooge oma mõõdikute inventuur klassifitseerituna juhtivaks või järgnevaks ning sihiks või kaitsepiirdeks ja stressitestige iga siht, küsides „kuidas võiks nutikas meeskond selle numbri tabada, tehes toote halvemaks“. Reguleeritud ja avalikes keskkondades avaldage kaitsepiirded sihtide kõrval, sest järelevalveasutus, mis näeb ainult pealkirjamõõdikut, ei suuda eristada tõelist avalikku väärtust manipuleeritud numbrist.

6. **Kui tarne midagi tarnib, kuidas päris tulemus avastusse tagasi siseneb või jääb tsükkel lahti?** Kahe rajaga arendus liitub ainult siis, kui tarnitud tulemused voolavad tagasi tõenditena järgmise vooru jaoks; kui tsükkel jääb lahti, tarnivad meeskonnad, tähistavad ja ei õpi iial, kas panus tasus end ära, seega samad testimata eeldused kordusid. Suures organisatsioonis on tagasisiderada see, kus vastutus kõige tõenäolisemalt lõhest läbi kukub: tarne omab väljalaset, analüütika omab töölauda ja keegi ei oma lubatud võtmetulemuse võrdlemist täheldatuga. Tooge oma kümme viimast tarnitud algatust ja küsige igaühe kohta, kas keegi kontrollis tulemusmõõdikut algse SMART sihi vastu ja kas see kontroll muutis järgmist otsust. Mitmeaastast rahastust pühendavate ettevõtte ja valitsuse programmide jaoks nimetage tempo ja omanik funktsioonide pensionile saatmiseks või skoobi muutmiseks, mis ei suutnud oma mõõdikut liigutada, sest tarnitud funktsioon, mida keegi üle ei vaata, muutub püsivaks kuluks ilma vastutatava ülevaatuseta.

## Sektori vaade

**Idufirma.** Pisikese meeskonna ja vähese rajaga on teie avastustorustik tahtlikult kerge, kuid mitte iial vahele jäetud: päev kliendiintervjuusid ja võlts-ukse test maksavad peaaegu mitte midagi nädalate vastu, mille vale ehitus põletab. Valige üks juhtiv indikaator, mis esindab teie põhiväärtust, sõnastage iga panus ühe ümberlükatava hüpoteesina ja tapke ideid enne koodi kirjutamist, mitte pärast. Ametlikud OKR-id on viie inimese puhul liialdus; üks aus mõõdetav tulemus tsükli kohta on piisav, et hoida kiirust muutumast edasiminekuta liikumiseks.

**Väikeettevõte.** Teil tõenäoliselt ei ole pühendatud uurijat ega tooteanalüütikut, seega käsitlege avastust harjumusena, mitte rollina: mõned struktureeritud vestlused päris klientidega ja lihtne mõõdik, mida te juba kogute. Ehita-versus-osta küsimus domineerib, sest enamik kvaliteediatribuute (usaldusväärsus, turve, juurdepääsetavus) on odavam hankida mainekalt tarnijalt kui ise spetsifitseerida ja jõustada. Kirjutage üks või kaks SMART sihti, et saaksite öelda, kas ostetud tööriist või väike ehitus tegelikult tulemust liigutas, ning vältige napi eelarve pühendamist funktsioonidele, mida keegi pole valideerinud soovitavaks.

**Suurettevõte.** Skaala muudab avastuse koordineerimisprobleemiks üle kümnete meeskondade: ilma jagatud OKR-tempo ja „tulemuse“ ühise määratluseta triivivad kohalikud eesmärgid ja dubleerivad ning valesti joondatud panused liituvad raisatud portfellideks. Standardiseerige, kuidas arhitektuuriliselt olulisi nõudeid kvantifitseeritakse, ja kodeerige need sobivusfunktsioonidena, nii et kvaliteediatribuute valitsetakse, mitte eeldatakse. Hallake avastust portfellina selgesõnaliste lõpetamiskriteeriumide ja tsükliga, mis söödab tarnitud tulemusmõõdikud tagasi järgmisse vooru, nii et juhtkond suunab mõju, mitte funktsioonide mahajäämuse põhjal.

**Riigisektor.** Hange ja mitmeaastane rahastus nõuavad kindlaid kohustusi, mis tõmbavad tugevalt väljundilepingute poole, ometi elab avalik väärtus tulemustes: teenindatud kodanikud, lõigatud ooteajad, vähendatud koormus. Raamistage programmid mõõdetavate avalike tulemuste ja läbiräägitamatute kvaliteediatribuutide (WCAG juurdepääsetavus, lihtne keel, turve) ümber ning tehke avastuse tõendid, sealhulgas kasutatavuse testimine abitehnoloogia kasutajatega, osaks kirjest, mida järelevalveasutused saavad auditeerida. Määratlege edu maksumaksja või kodaniku tulemustena, mitte tarnitud moodulitena, nii et „me ehitasime selle, mida leping ütles“ ei saaks iial asendada tulemust, mis iial ei realiseerunud.

## Näited

**Idufirma.** Nelja inimese seemnejärgu meeskond, kes ehitab ajakavarakendust juuksurisalongidele, on kiusatuses ehitada veebibroneerimise vidina, sest mõned valjuhäälsed kasutajad seda palusid. Selle asemel käitavad nad nädala avastust: viis omaniku intervjuud, võlts-ukse nupp „Broneeri veebis“ turunduslehel ja üks juhtiv indikaator (mittesaabumisega lõppevate vastuvõttude protsent). Intervjuud ja klikiandmed paljastavad, et mittesaabumised, mitte broneerimine, on päris valu, seega kirjutavad nad ühe SMART võtmetulemuse (vähendada mittesaabumisi 22%-lt alla 10%-ni pilootsalongides sel kvartalil) ja tarnivad esmalt väikese tagatisraha-ja-meeldetuletuse funktsiooni, tappes broneerimisvidina enne selle rea kirjutamist.

**Suurettevõte.** Jaepanga maksete rühm asendab funktsioonide arvu teekaardi kolme kvartaalse OKR-iga, millest üks on „Tehke igapäevased maksed hetkelisena tundvaks“ võtmetulemustega p95 ülekande kinnitusaja, esimese katse edukuse määra ja maksetega seotud tugikontaktide kohta. Süsteemi kvaliteediatribuudid on ette spetsifitseeritud (99,99% käideldavus, alla sekundi kinnitus, PCI-DSS (Payment Card Industry Data Security Standard) skoop minimeeritud) ja ühendatud tarnega sobivusfunktsioonidena. Avastus käitab iganädalasi kliendiintervjuusid ja võlts-ukse teste enne inseneeria kohustamist. Kaks kandidaatfunktsiooni tapetakse avastuses, sest need ei liiguta juhtivaid indikaatoreid (säästes hinnangulist kahte kvartalit ehituspingutust), samal ajal kui väiksem, glamuurita latentsuse parandus liigutab võtmetulemust kõige rohkem.

**Riigisektor.** Riiklik maksuamet, mis moderniseerib veebipõhist deklareerimist, seab programmi eesmärgiks „Vähendada tavamaksumaksjate deklareerimise koormust“ SMART võtmetulemustega: lõigata mediaani deklareerimisaega 45-lt 20 minutile, tõsta edukat iseteeninduse lõpuleviimist 60%-lt 85%-le ning täita WCAG 2.2 AA ja lihtsa keele standardeid läbiräägitamatute kvaliteediatribuutidena. KPI-sid (tööaeg deklareerimishooajal, kõnekeskuse maht) jälgitakse kaitsepiiretena. Avastus kasutab modereeritud kasutatavuse testimist päris maksumaksjatega, sealhulgas abitehnoloogia kasutajatega, enne iga väljalaset. Kuna edu on määratletud maksumaksja tulemustena, mitte tarnitud moodulitena, saab programm näidata järelevalveasutustele mõõdetavat avalikku väärtust, mitte ainult kulutusi.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Avastustorustiku tulu domineerib **vältitud raiskamine**. Tööstuse kogemus, mida kajastavad kontrollitud eksperimentide programmid suurtes tehnoloogiafirmades, leiab korduvalt, et suur osa ehitatud funktsioonidest, sageli viidatud ümber poole või rohkem, ei anna mõõdetavat paranemist või kahjustavad aktiivselt sihtmõõdikut. Oletame, et isegi veerand meeskonna ehitusvõimekusest läheb ideedele, mille avastus oleks odavalt tapnud. Torustik tasub end siis paljukordselt ära: nädal kasutajauuringut ja võlts-ukse test maksab peaaegu mitte midagi inseneeria kvartali vastu, pluss kasutamata funktsiooni jooksev hoolduskoormus.

**[Omamise kogukulu](https://en.wikipedia.org/wiki/Total_cost_of_ownership)** (TCO) raamistus loeb, sest valideerimata funktsioonid ei ole pärast käivitust tasuta. Iga tarnitud funktsioon kannab igavest kulu: hooldus, testimine, turbepind, tugi ja kognitiivne koormus (peatükk 10.4). Halva idee tapmine avastuses väldib mitte ainult ehituskulu, vaid kogu omamise saba. Selgesõnalised kvaliteediatribuudid järgivad sama loogikat: usaldusväärsuse ja juurdepääsetavuse spetsifitseerimine SMART sihtidena ette on palju odavam kui nende tagantjärele paigaldamine pärast katkestust, rikkumist või kohtuasja.

Juhtumi esitamiseks juhtkonnale nihutage vestlus „kui palju me tarnime“ vestluseks „kui palju me liigutame mõõdikuid, mis loevad“ ja näidake mõnda konkreetset näidet kallitest funktsioonidest, mis ei liigutanud midagi. Kasutuselevõtu kulu on tagasihoidlik (uuringuvõimekus, OKR-tempo ja distsipliin SMART kriteeriumide kirjutamiseks) ning *mitte* kasutuselevõtu peamine risk on vaikne, loendamata ja liituv.

## Antimustrid ja lõksud

- **Funktsioonide teekaardid, mis esinevad strateegiana:** väljundite nimekirjad ilma väljendatud tulemuse või mõõdikuta.
- **Võtmetulemused, mis on ülesanded:** „käivita X“ asemel „paranda Y Z võrra“.
- **OKR-teater:** eesmärgid kirjutatud, arhiveeritud ja iial üle vaatamata ega hindamata.
- **Allapoole seatud või kangelaslikud OKR-id:** sihid, mis on seatud 100% garanteerimiseks (midagi ei õpita) või fantaasia venitus ilma plaanita.
- **Spetsifitseerimata kvaliteediatribuudid:** usaldusväärsus, turve ja juurdepääsetavus eeldatud, mitte kvantifitseeritud, seejärel avastatud tootmises.
- **Edevusmõõdikud:** mõõdud, mis lähevad alati üles ja ei ennusta midagi.
- **Avastus ühekordse faasina:** „avastussprint“ ette, siis edasist valideerimist pole.
- **Lahenduse ehitamine enne eelduse testimist:** odavaima eksperimendi vahelejätmine, sest meeskond on kindel.
- **Mõõdiku fikseerumine ja [Goodharti seadus](https://en.wikipedia.org/wiki/Goodhart%27s_law):** kui mõõt muutub sihiks, lakkab see olemast hea mõõt; tasakaalustage kaitsepiirde KPI-dega.

## Küpsusmudel

- **Tase 1, algatamine:** Töö on määratletud funktsioonidena teekaardil ja edu on „me tarnisime selle“. Selgesõnalisi tulemusmõõdikuid ega kvaliteedisihte pole; avastus toimub kogemata, kui üldse, ja otsuseid juhib kõige valjem arvamus.
- **Tase 2, arendamine:** OKR-id ja KPI-d on olemas mõnel meeskonnal, kuid mitte teistel; eesmärgid on väljendatud, kuid sageli väljundikujulised; kvaliteediatribuudid on nimetatud, kuid kvantifitseerimata. Meeskond võib käitada ühekordse „avastussprindi“, siis lõpetada valideerimise, kui ehitus algab, seega praktika on päris, kuid organisatsiooni ulatuses ebajärjekindel.
- **Tase 3, standardimine:** Järjepidev OKR-tempo, mis on joondatud strateegiaga, SMART võtmetulemused ning spetsifitseeritud, testitavad kvaliteediatribuudid on dokumenteeritud ja oodatud organisatsiooni ulatuses. Avastus on tunnustatud, mehitatud tegevus hüpoteeside ja eksperimentidega ning arhitektuuriliselt olulised nõuded tuvastatakse iga algatuse jaoks, mitte ei eeldata.
- **Tase 4, juhtimine:** Portfelli mõõdetakse lähtetasemete vastu. Juhtivaid ja järgnevaid indikaatoreid, avastuse tabamusmäära ja tulemust, mida iga tarnitud panus tegelikult liigutas, jälgitakse selle SMART sihi vastu; hüpoteese hinnatakse tõendite põhjal ja lõpetamiskriteeriume jõustatakse; sobivusfunktsioonid raporteerivad kvaliteediatribuudi vastavust pidevalt, nii et triiv spetsifitseeritud usaldusväärsuse, jõudluse või juurdepääsetavuse sihist tabatakse andmetega, mitte intsidendis.
- **Tase 5, orkestreerimine:** Pidev kahe rajaga avastus on lõimitud portfelli, riski ja eelarvestamisega; valideeritud panused voolavad püsivalt tarnesse ja tulemusmõõdikud looopivad automaatselt tagasi järgmise vooru suunamiseks. Juhtivad indikaatorid suunavad investeeringuid ning organisatsioon rutiinselt saadab pensionile, muudab skoopi ja tasakaalustab algatusi ümber tõendite põhjal, kohandades torustikku ennast, kui turg ja mõõdikud nihkuvad.

## Arutelumõtted

1. Vaadake oma praegust teekaarti: mitu punkti nimetavad mõõdetava tulemuse versus lihtsalt tarnitava funktsiooni?
2. Millised teie meeskonna võtmetulemused on tegelikult varjatud ülesanded ja kuidas te need ümber kirjutaksite?
3. Millistest süsteemi kvaliteediatribuutidest teie toode sõltub, mida pole iial selgesõnaliselt kvantifitseeritud?
4. Milline on odavaim eksperiment, mis oleks teie viimase ebaõnnestunud funktsiooni enne ehitamist tapnud?
5. Kuidas lahendate pinge kindlate kohustuste, mida eelarvestamine/hange nõuab, ja õppimise vahel, mida head tulemused vajavad?
6. Millised teie KPI-dest jätkaksid tõusmist isegi siis, kui toode läheks halvemaks?

## Põhijäreldused

- Avastustorustik otsustab *mida* ja *miks* ning määratleb edu **enne**, kui tarne ressursse pühendab.
- Kasutage **OKR-e** muutuse jaoks, mida soovite, **KPI-sid** tervise jaoks, mida säilitate, ning klassifitseerige mõõdikud juhtivateks või järgnevateks.
- Käsitlege **süsteemi kvaliteediatribuute** selgesõnaliste, kvantifitseeritud, testitavate nõuetena, mitte eeldustena.
- Tehke iga eesmärk, võtmetulemus ja vastuvõtukriteerium **SMART**.
- Käitage avastust **pidevalt ja paralleelselt** tarnega; valideerige kõige riskantsemaid eeldusi odavalt.
- Domineeriv ROI on **vältitud raiskamine**: nii ehituskulu kui kasutamata funktsioonide igavene TCO.
- Sulgege tsükkel: tarnitud **tulemusmõõdikud** (peatükk 11.2) on peamised tõendid avastuse järgmise vooru jaoks.

## Viited ja lisalugemine

- *Measure What Matters*, John Doerr (OKR-ide kohta).
- *Radical Focus*, Christina Wodtke (OKR-id praktikas).
- *Continuous Discovery Habits*, Teresa Torres (võimaluste-lahenduste puud, kahe rajaga avastus).
- *Inspired* ja *Empowered*, Marty Cagan (tooteavastus ja tulemusmeeskonnad).
- *Lean Analytics*, Alistair Croll ja Benjamin Yoskovitz (juhtivad indikaatorid, edevusmõõdikud).
- *The Lean Startup*, Eric Ries (ehita-mõõda-õpi, valideeritud õppimine).
- *Escaping the Build Trap*, Melissa Perri (tulemused väljundite asemel).
- *Outcomes Over Output*, Joshua Seiden.
- *Software Architecture in Practice*, Bass, Clements, Kazman (kvaliteediatribuudid).
- Doran, G. T., "There's a S.M.A.R.T. way to write management's goals and objectives" (*Management Review*, 1981): SMART kriteeriumide päritolu.
