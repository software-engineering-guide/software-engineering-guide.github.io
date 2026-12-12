# 2.15 Silumine ja tõrkeotsing

## Ülevaade ja motivatsioon

Silumine on distsiplineeritud töö, millega selgitatakse välja, miks süsteem teeb midagi, mida ta ei peaks, ja tõrkeotsing on sama oskus, mida rakendatakse töötavale tootmissüsteemile ajasurve all. Mõlemad on [teaduslik meetod](https://en.wikipedia.org/wiki/Scientific_method) defektidele rakendatuna: vaatlete üllatavat käitumist, sõnastate põhjuse hüpoteesi, kavandate katse, mis kinnitaks või lükkaks selle ümber, ja laske tõenditel, mitte aimdusel, öelda, mida muuta. Nii tehtuna on silumine õpitav ja õpetatav inseneerioskus. Pärimusena tehtuna muutub see ebausuks: juhuslike ridade muutmine, serverite taaskäivitamine ja lootmine.

Suures meeskonnas on erinevus kallis. Üks raske defekt võib tõmmata kaasa insenerid mitmest teenusest, kulutada valvetunde ja seisata väljalaske. Kui igaüks silub instinkti järgi, see vaev ei liitu, sest keegi ei suuda taasesitada ega seletada, mida teine proovis. Kui meeskond jagab meetodit (kõigepealt taasesitage, isoleerige otsinguga, jäädvustage viga läbikukkuvas testis, siis parandage), muutub sama vaev korratavaks protsessiks ja kasvavaks regressioonikomplektiks. Silumine on tihedalt seotud testimisstrateegia (peatükk 2.4), tarkvara kvaliteedi (peatükk 2.11) ja konstrueerimisharjumustega (peatükk 2.9), mis teevad koodi üldse diagnoositavaks.

Suurettevõtete ja riigiasutuste keskkonnas panused tõusevad. Ettevõtte defektid ületavad teenuste ja meeskondade piire, nii et sümptomit nägev inimene on harva see, kes omab põhjust. Riigisüsteemid lisavad piiranguid, mida enamik insenere kunagi ei kohta: õhupiluga või piiratud keskkonnad, kus tootmisele silurit ei saa külge ühendada, taasesitatavad ehitused, mida tuleb diagnoosida artefaktidest, ja auditirajad, mis peavad salvestama, mida muutsite ja miks. Kõigil kolmel juhul on eesmärk sama: asendage oletamine tõendiga.

## Põhiprintsiibid

- **Taasesitage enne teoretiseerimist.** Viga, mida te ei saa nõudmisel esile kutsuda, on kuulujutt, mitte defekt.
- **Silumine on hüpoteesi testimine.** Sõnastage, mida usute, siis kavandage odavaim katse, mis võiks teid valeks tõestada.
- **Lugege kõigepealt veateadet ja virnajälge.** Süsteem ütleb tavaliselt, kus see katki läks, enne kui muudate ühtki rida.
- **Otsige probleemiruumis, mitte ärge skaneerige seda.** Poolitage kahtlusalune piirkond igal sammul, mitte ärge lugege ülalt alla.
- **Taandage miinimumini.** Kooride juhtum, kuni jääb ainult oluline päästik.
- **Üks muudatus korraga.** Haavlipüssiredigeerimised hävitavad tõendid, mis oleksid öelnud, milline muudatus luges.
- **Jäädvustage viga läbikukkuvas testis enne parandamist.** Parandus on tõestatud ainult siis, kui see test läheb roheliseks ja jääb roheliseks.
- **Leidke algpõhjus, mitte lähim sümptom.** Sümptomit peitev lapp jätab defekti naasma.

## Soovitused

### Taasesitage defekt usaldusväärselt enne millegi muutmist

Esimene töö on usaldusväärne taasesitus: sammude kogum või automaatne juhtum, mis kutsub vea nõudmisel esile. Ilma selleta ei saa te päris parandust kokkusattumusest eristada, sest sümptom võib tulla ja minna põhjustel, mida te kunagi ei juhtinud. Fikseerige sisendid, keskkond, versioonid ja ajastus. Kui viga on katkendlik, jahtige peidetud muutujat, mis selle ilmuma paneb (konkreetne andmekirje, kella piir, samaaegne päring), kuni taasesitus on kindel. Usaldusväärne taasesitus on silumise kõige väärtuslikum artefakt, sest kõik pärast seda muutub mõõdetavaks.

### Lugege veateadet, logisid ja virnajälge enne koodi puutumist

Enne ühegi teooria sõnastamist lugege, mida süsteem on juba öelnud. [Virnajälg](https://en.wikipedia.org/wiki/Stack_trace) (kirje kutseahelast rikke hetkel) nimetab tavaliselt faili, rea ja järjestuse, mis ebaõnnestus. Erandi teade, selle ümber olevad logiread ja skoobis olevad väärtused kitsendavad otsingut enne, kui olete midagi muutnud. Insenerid raiskavad tunde teoretiseerides põhjuste üle, mille virnajälg välistas esimesel real. Käsitlege veaväljundit esimese tunnistajana, lugege seda hoolikalt ja täielikult ning alles siis otsustage, mida uurida.

### Isoleerige probleemiruumi kahendotsinguga

Ärge skaneerige koodi ülalt alla. Otsige selles. Kasutage [kahendotsingut](https://en.wikipedia.org/wiki/Binary_search_algorithm): leidke punkt, kus olek on veel hea, ja punkt, kus see on juba halb, siis kontrollige keskpunkti ja korrake, poolitades igal korral kahtlusalust piirkonda. See muudab tuhande rea otsingu kümneks küsimuseks. Kui taandareng tekkis commit'ide vahemikus, rakendage sama ideed ajaloole poolitamisega: `git bisect` käib läbi commit'ide vahemiku ja te märgite iga redaktsiooni heaks või halvaks, kuni see nimetab täpse defekti toonud muudatuse. Automatiseerige hea-või-halva test ja poolitamine käivitab end ise.

### Taandage minimaalse taasesitatava näiteni

Kui suudate vea esile kutsuda, kahandage seda. [Minimaalne taasesitatav näide](https://en.wikipedia.org/wiki/Minimal_reproducible_example) on väikseim sisend ja koodirada, mis ikka ebaõnnestub: eemaldage andmeid, funktsioone ja samme, kuni iga edasine eemaldamine paneb vea kaduma. Taandamine pole hõivatuse tekitamine; iga eemaldatud element on välistatud põhjus, nii et minimaalne juhtum viitab sageli otse defektile. Kui sisend on suur või struktureeritud, automatiseerige kahandamine [delta-silumisega](https://en.wikipedia.org/wiki/Delta_debugging), algoritmiga, mis eemaldab süsteemselt läbikukkuva sisendi tükke, et leida minimaalne läbikukkuv alamhulk. Väike iseseisev taasesitus on ka parim võimalik veateade teisele meeskonnale anda.

### Instrumenteerige logidega, siis kasutage interaktiivset silurit

Sobitage tööriist veaga. Logimine ja sihitud instrumenteerimine on parimad, kui peate nägema käitumist ajas, protsesside vahel või keskkonnas, mida ei saa peatada. Interaktiivne silur, mis laseb seada katkestuspunkte, käia rida-realt ja uurida elavat olekut, on parim, kui saate koodi kohapeal käitada ja peate üht täitmist lähedalt jälgima. Lisage instrumenteerimine teadliku katsena, mis on seotud hüpoteesiga, mitte hajutatud prindilausetena, ning eemaldage see või ülendage see püsivaks struktureeritud logimiseks, kui viga on lahendatud. Tootmises toetuge jälgitavusel põhinevale silumisele: suure kardinaalsusega sündmused ja hajutatud jälitamine (peatükk 9.2) lasevad jälgida üht päringut läbi paljude teenuste, mis on sageli ainus viis siluda hajussüsteemi, millele silurit ei saa külge ühendada.

### Kirjutage viga tabav läbikukkuv test enne parandamist

Enne paranduse kirjutamist kirjutage test, mis ebaõnnestub vea tõttu. See teeb kolm asja korraga: tõestab, et mõistate põhjust päriselt, määratleb täpselt, mida „parandatud“ tähendab, ja muutub püsivaks valveks. Siis tehke parandus ja vaadake testi roheliseks minemas. See test liitub nüüd komplektiga [regressioonitesti](https://en.wikipedia.org/wiki/Regression_testing) valvena, nii et sama defekt ei saa märkamatult naasta. See tava seob silumise otse testimisstrateegiaga (peatükk 2.4): iga lahendatud raske viga jätab komplekti tugevamaks, kui selle leidis, ja ebastabiilne test saab sama kohtlemise (taasesitage mittedeterminism, siis valvake selle vastu), mitte uuesti proovimise märkust.

### Leidke algpõhjus ja hoidke analüüs süüdistustevaba

Sümptomi parandamine pole vea parandamine. Jälitage rike tagasi tõelise päritoluni, küsides igal kihil miks, kuni jõuate põhjuseni, mille saate eemaldada, mitte varjata. Tootmisse jõudnud defektide puhul tehke süüdistustevaba algpõhjuse analüüs osana intsidentide haldamisest (peatükk 9.3): keskenduge süsteemi ja protsessi tingimustele, mis lasid vea tarnida ja ellu jääda, mitte kunagi rea kirjutanud inimesele. Süüdistamine ajab info põranda alla ja silumine töötab infol. Tulemus on nii parandus kui ka muudatus selles, kuidas defektiklass järgmisel korral varem tabatakse.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Logimine ja instrumenteerimine | Töötab tootmises ja hajussüsteemides; jäädvustab käitumise ajas | Müra, kulu ja logide laialivalgumine; võib ajastusvigu häirida |
| Interaktiivne silur | Täpne elava oleku uurimine; kiire kohalike vigade puhul | Kasutu piiratud või õhupiluga tootmises; võib peita samaaegsusvigu |
| Taasesitus-esimesena distsipliin | Muudab oletamise mõõtmiseks; võimaldab läbikukkuva testi | Alguses aeglane; mõnda viga on tõesti raske esile kutsuda |
| Kahendotsing ja poolitamine | Kiire isoleerimine, isegi võõras koodis | Vajab usaldusväärset hea-või-halva testi; raske, kui vead mõjutavad üksteist |
| Delta-silumise taandamine | Kahandab tohutud sisendid automaatselt päästikuni | Seadistuskulu; eeldab, et rike on deterministlik |
| Parandage sümptom kohe | Taastab teenuse kiiresti surve all | Jätab algpõhjuse naasma; kogub võlga |

Keskne pinge on kiirus kindluse vastu. Tootmisintsidendi ajal võib olla vaja kõigepealt verejooks peatada (tagasipööramine või sümptomi lapp) teenuse taastamiseks ja see on õigustatud. Viga on seal peatumine. Lahendage pinge, eraldades kaks tööd: leevendage kiiresti kasutajate kaitseks, siis taasesitage, leidke algpõhjus ja lisage regressioonivalve, enne kui loete defekti suletuks. Järelkäiguta sümptomi parandus on viga, millega olete nõustunud uuesti kohtuma.

## Küsimused meeskonnaga arutamiseks

1. **Kui keegi põrkub raske veaga, mida tehakse esimesena ja kas see on taasesitamine või oletamine?** Aus vastus näitab, kas meeskonnal on ühine meetod või toatäis eraviisilist pärimust. Paluge inimestel jutustada valjusti oma viimast rasket defekti: kas kõigepealt saadi usaldusväärne taasesitus või hakati koodi muutma ja asju taaskäivitama? Taasesitamist eelistav meeskond saab vea inimeste vahel üle anda, sest taasesitus rändab kaasa; oletav ei saa, sest iga katse on kordumatu. See loeb meeskonna kasvades rohkem, sest sümptomit nägev inimene on üha vähem see, kes saab selle parandada. Kui vaikimisi tehakse oletusi, leppige kokku normiks taasesitus esimesena ja tehke puhtast taasesitusest veapileti sissepääsuhind.

2. **Kas parandatud vead tulevad tagasi ja kas teaksime, kui tuleksid?** Naasev defekt on defekt, mille algpõhjust pole kunagi eemaldatud ja mille parandust pole testiga valvatud. Võtke eelmise kvartali intsidendid ja taasavatud piletid ning loendage, mitu olid kordused või varasemate vigade lähisugulased. Iga kordus on tõend, et meeskond lappis sümptomit, jättis läbikukkuva testi vahele või peatas algpõhjuse analüüsi liiga vara. Lahendus on reegel: ühtki viga ei suleta, kuni vanal käitumisel läbikukkuv test läbib uuel ja liitub komplektiga. Tooge üks hiljutine korduv viga ja küsige, milline valve oleks selle tabanud, sest see valve ongi see, mis puudus.

3. **Kas saame oma tootmissüsteeme üldse siluda, arvestades, kuidas me neid puutuda tohime?** Suurettevõtete ja eriti riigiasutuste keskkondades ei saa sageli silurit külge ühendada, päris andmetega taasesitada ega töötavat süsteemi auditirajata muuta. Kui teie ainus silumistehnika on kohalik interaktiivne silur, olete pime just seal, kus raskeimad vead elavad. Küsige, millise tõendi jätab tootmisrike tegelikult maha: struktureeritud logid, hajutatud jäljed (peatükk 9.2), tuumatõmmised või taasesitatavad ehituse artefaktid. Otsustage nüüd, mida peate vaikimisi jäädvustama, et tulevane intsident oleks diagnoositav, sest juba juhtunud rikkele instrumenteerimist lisada ei saa. Reguleeritud keskkonnas kinnitage, et sama jälg täidab ka auditikohustused.

4. **Kui tootmisintsident sunnib verejooksu kiiresti peatama, kuidas tagame, et algpõhjus siiski hiljem leitakse?** Intsidendi ajal on tagasipööramine või sümptomi lapp õige esimene käik kasutajate kaitseks, kuid oht on, et pilet sulgub teenuse naasmise hetkel ja aluseks olevat defekti ei diagnoosita kunagi. Suures meeskonnas kuhjub võlg just siin nähtamatult, sest sama rikkeklass kerkib kuid hiljem esile teises teenuses teise valveinseneri juures. Tooge viimased paar kõrgeima raskusastme intsidenti ja kontrollige igaüht: kas leevendusele järgnesid taasesitus, algpõhjuse analüüs ja regressioonivalve või lõppes lugu „teenus taastatud“ juures? Leppige kokku selge reegel, et leevendatud intsident jääb avatuks, kuni algpõhjus on mõistetud ja valvatud, ning nimetage, kes järelkäigu omab. Suurettevõtte ja riigiasutuse keskkonnas siduge see intsidentide haldamise protsessiga (peatükk 9.3), nii et intsidendijärgne ülevaatus on kohustuslik auditeeritav samm, mitte viisakus, mis libiseb, kui järgmine tulekahju algab.

5. **Kui palju rikkest saame tegelikult tagantjärele rekonstrueerida ja kes otsustas, mida vaikimisi jäädvustame?** Juba juhtunud rikkele instrumenteerimist lisada ei saa, seega on iga intsidendi diagnoositavus ette fikseeritud logide, jälgede, mõõdikute ja tõmmistega, mida otsustasite väljastada. Vastukaal on kulu ja müra: suure kardinaalsusega sündmused ja täielik jälitamine pole tasuta ning ülelogimine matab signaali, paisutades samas salvestusmahtu ja reguleeritud kontekstis andmesäilituse riski. Tooge päris hiljutine intsident ja küsige, millise tõendi see jättis, siis töötage tagasi selle juurde, mida oleksite soovinud jäädvustada ja mida selle hoidmine maksaks. Otsustage teadlikult, millised signaalid on vaikimisi sees ja millised valimiga või valikulised, ning salvestage see otsus, et see oleks poliitika, mitte juhus. Suurettevõtte või riikliku süsteemi puhul lisage, kes vastutab selle jälgitavuse eelarve eest ja kas jäädvustatud jälg täidab ka auditi, privaatsuse ja andmete asukoha kohustusi.

6. **Kas käsitleme silumist õpetatava mõõdetava oskusena või imendavad uued insenerid seda osmoosi teel?** Silumine on õpitav, kuid enamik meeskondi ei õpeta seda kunagi selgelt, nii et nooremad pärivad lähima pärimuse ja taasesitus-esimesena meetod levib ebaühtlaselt või üldse mitte. Pinge on, et teadlik õpetamine (paaristöö raskete vigade kallal, intsidendijärgsete leidude kirjapanek, mõõdikute jälgimine) maksab vanema aega, mida näib alati mujal vaja olevat. Tooge arutelule kaks arvu: korduvate defektide määr ja diagnoosimise aeg, sest kui te neid mõõta ei saa, ei saa öelda, kas meetod paraneb või laguneb. Kaaluge, kas sisseelamine sisaldab päris silumisharjutust ja kas algpõhjuse leiud tegelikult toidavad varasemat tuvastamist. Suures või avalikus organisatsioonis on dokumenteeritud mõõdetud silumistava ka inseneeriarangruse tõend, mida audiitorid, reguleerijad ja järelevalveorganid üha enam näha ootavad.

## Sektori vaade

**Idufirma.** Käputäie inseneride ja ilma lõtkuta on eesmärk teha vigu odavalt taasesitatavaks ja võimatuks unustada, mitte ehitada rasket protsessi. Toetuge `git bisect`-ile, kiirele kohalikule taasesitusele ja ühele läbikukkuvale testile iga parandatud vea kohta, sest see harjumus maksab minuteid ja lõpetab sama defekti eest kordusmaksmise, kui proovite tarnida. Jätke ametlikud intsidendijärgsed ülevaatused vahele, kuid ärge kunagi jätke vahele regressioonitesti: see on ainus piisavalt väike artefakt, mida alati endale lubada, ja piisavalt väärtuslik, mida alati hoida.

**Väikeettevõte.** Tõenäoliselt pole teil eraldi töökindluse või jälgitavuse spetsialisti ja tööriistaeelarve on kitsas, seega eelistage seda, mida pinu juba annab: loetavad virnajäljed, struktureeritud logid ning ostetud raamistikesse ja majutatud teenustesse sisse ehitatud jälitamine. Uut platvormi hinnates kaaluge, kui diagnoositavaks see rikked teeb, sest odav tööriist, mis peidab, mis läks valesti, maksab oletamise ajas palju rohkem, kui litsents säästis. Taasesitus esimesena ja üks muudatus korraga on tasuta distsipliinid, mis tasuvad kõige kiiremini, kui kellelgi pole varuks tunde.

**Suurettevõte.** Teie rasked vead ületavad teenuste ja meeskondade piire, nii et sümptomit nägev inimene omab põhjust harva ja ühine meetod loeb rohkem kui ühegi inimese oskus. Standardige meeskondade vahel taasesitus esimesena, kahendotsinguga isoleerimine, läbikukkuv test enne parandust ja süüdistustevabad intsidendijärgsed ülevaatused ning investeerige hajutatud jälitamisse (peatükk 9.2), et üht päringut saaks teenuste vahel jälgida. Juhtige silumist mõõdetud võimekusena: jälgige korduvate defektide määra ja diagnoosimise aega ning toitke algpõhjuse leiud tagasi varasemasse tuvastamisse, et sama rikkeklass ei tuuritaks teie teenusekaardil.

**Riigisektor.** Hankereeglid, piiratud keskkonnad ja avalik vastutus kujundavad, kuidas te üldse siluda tohite. Sageli ei saa te silurit tootmisele külge ühendada ega kodanike andmeid sülearvutisse kopeerida, seega kavandage diagnoosimine lubatu põhjal: taasesitatavad ehitused, sünteetilised kirjed isoleeritud enklaavis ning vaikimisi jäädvustatud struktureeritud logid ja jäljed. Salvestage iga diagnostiline samm ja iga muudatus auditirajal ning nõudke, et tarnijad avaksid piisavalt telemeetriat ja ehituse taasesitatavust, et saaksite rikkeid sõltumatult uurida, mitte sõltuda tarnija sõnast.

## Näited

**Idufirma.** Nelja inseneriga meeskond näeb ostu vormistamist ebaõnnestumas osale kasutajatest, kuid mitte kunagi testimisel. Oletamise asemel saab üks insener usaldusväärse taasesituse, mängides uuesti täpset läbikukkunud päringu sisu, siis loeb virnajälge, mida oli eiratud, mis viitab kuupäeva parsimise kutsele. Kiire `git bisect` nädala commit'ide üle nimetab muudatuse, mis vahetas kuupäevateeki. Kirjutatakse läbikukkuv test probleemse ajatempliga, parandatakse parser, vaadatakse testi roheliseks minemas ja hoitakse see komplektis. Kogu uurimine võtab pärastlõuna, sest taasesitati enne teoretiseerimist, ja viga ei naase kunagi.

**Suurettevõte.** Makseplatvorm näeb katkendlikke ajalõppe, mida ükski meeskond üksi ei oska seletada, sest sümptom ilmneb ostu vormistamisel, kuid põhjus elab kolme teenuse kaugusel. Valveinsenerid kasutavad hajutatud jälitamist (peatükk 9.2), et jälgida üht läbikukkuvat päringut üle teenusepiiride, ja leiavad allavoolu kutse, mis aeg-ajalt samaaegsel koormusel tupikusse jookseb, klassikaline [võidujooksu olukord](https://en.wikipedia.org/wiki/Race_condition), kus tulemus sõltub lõimede ebaõnnelikust ajastusest. Nad taasesitavad selle koormustestiga, jäädvustavad läbikukkuvas integratsioonitestis, parandavad lukustuse ja peavad süüdistustevaba intsidendijärgse ülevaatuse (peatükk 9.3), mis lisab jälitusvahemiku ja häire, nii et järgmine juhtum tabatakse minutitega, mitte päevadega.

**Riigisektor.** Toetuste asutus käitab juhtumisüsteemi õhupiluga keskkonnas, kus insenerid ei saa silurit tootmisele külge ühendada ega kodanike andmeid sülearvutisse kopeerida. Kooskõlastamisel ilmneb arvutusdefekt. Meeskond silub sellest, mida keskkond lubab: struktureeritud logid, taasesitatav ehitus, mille saab püsti panna isoleeritud testenklaavis, ja sünteetilised kirjed, mis taasloovad läbikukkuva juhtumi. Iga diagnostiline samm salvestatakse auditirajal, parandus tarnitakse tõendiks läbikukkunud-siis-läbinud testiga ning algpõhjuse analüüs toidab uut väljalaske-eelset kontrolli. Kuna taasesitus kasutas sünteetilisi andmeid, ei lahkunud piirist ühtki kodaniku kirjet.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Distsiplineeritud silumise tasuvust mõõdetakse inseneeriatundides, mida ei kulutata oletamisele, ja defektides, mis ei kordu. Diagnoosimata katkendlik viga võib neelata päevi vanema aega ja korduvaid valveeskalatsioone; taasesitus-esimesena meetod muudab selle piiritletud delegeeritavaks ülesandeks ja läbikukkuva testi harjumus lõpetab sama defekti eest järgmises kvartalis uuesti arve esitamise. Suures organisatsioonis on sama vea eest mitte kunagi kordusmaksmise liituv mõju märkimisväärne ja parandab otse muudatuste ebaõnnestumise määra ja keskmist taastumisaega, mida juhtkond juba jälgib.

Omamise kogukulu on valdavalt koolitus ja tööriistad ning see on tagasihoidlik. Vaja on ühiseid kokkuleppeid (taasesitus esimesena, üks muudatus korraga, läbikukkuv test enne parandust), tööriistaketis juba levinud silureid ja jälitamist ning peatükis 9.2 kirjeldatud jälgitavuse investeeringut. Suurem varjatud kulu on alternatiiv: ebausukultuur, kus insenerid teevad haavlipüssimuudatusi, sümptomeid lapitakse ja need naasevad ning valvekoormus kasvab piiramatult. Ainuüksi valveröögatuse vähendamine õigustab sageli investeeringut ja juhtkonnale on põhjendus lihtsaim esitada kui vähem korduvaid intsidente ja kiirem taastumine harjumuste ja instrumenteerimise ühekordse hinnaga.

## Antimustrid ja lõksud

- **Haavlipüssisilumine:** paljude asjade korraga muutmine, nii et isegi parandus ei õpeta põhjuse kohta midagi.
- **Parandamine taasesitamata:** võidu kuulutamine vea üle, mida te ei suutnud kunagi nõudmisel esile kutsuda.
- **Veaväljundi eiramine:** teoretiseerimine põhjuste üle, mille virnajälg juba välistas.
- **Sümptomi lappimine:** sümptomi vaigistamine, samas kui algpõhjus jääb naasma.
- **Prindilausete laialivalgumine:** koodi jäetud hajutatud siluväljund, mis lisab hüpoteesiga seotud katse asemel müra.
- **Regressioonitesti vahelejätmine:** vea parandamine ilma valveta, nii et see võib vaikselt naasta.
- **Ebastabiilsete testide uuesti proovimine:** mittedeterminismi peitmine korduskatsetega, selle asemel et siluda aluseks olevat võidujooksu või [heisenbugi](https://en.wikipedia.org/wiki/Heisenbug), viga, mis muutub või kaob hetkel, mil üritate seda vaadelda.
- **Süüdistustel põhinevad intsidendijärgsed ülevaatused:** autori karistamine, mis ajab silumiseks vajaliku info põranda alla.

## Küpsusmudel

- **Tase 1, algatamine:** silumine on individuaalne pärimus ja reaktsioon. Insenerid oletavad, teevad haavlipüssimuudatusi ja taaskäivitavad asju. Vigu parandatakse sümptomil, taasesitusi on harva ja samad defektid korduvad. Tootmine on vaevu diagnoositav ja keegi ei saa viga teisele üle anda, sest ükski katse pole korratav.
- **Tase 2, arendamine:** mõned insenerid taasesitavad usaldusväärselt, loevad virnajälgi ja kasutavad silureid, kuid praktika on ebajärjekindel ning erineb inimeselt inimesele ja meeskonniti. Logimine on olemas, kuid mürarikas ja struktureerimata. Parandused tarnitakse vahel läbikukkuva testiga, sageli mitte, ja algpõhjuse analüüs toimub ainult siis, kui keegi nõuab.
- **Tase 3, standardimine:** taasesitus esimesena, kahendotsinguga isoleerimine, üks muudatus korraga ja läbikukkuv test enne parandust on dokumenteeritud meeskonnanormid, mis on jõustatud kogu organisatsioonis. Poolitamine ja delta-silumise taandamine on tavapraktika. Tootmises on struktureeritud logimine ja jälitamine (peatükk 9.2) ning süüdistustevabad intsidendijärgsed ülevaatused (peatükk 9.3) on standardne vastus igale läbilipsanud defektile.
- **Tase 4, juhtimine:** silumistava mõõdetakse ja juhitakse lähtetaseme suhtes. Korduvate defektide määra, diagnoosimise aega, taasavatud piletite arvu ja regressioonitestiga tarnitud paranduste osa jälgitakse meeskonniti ja vaadatakse üle kindla rütmiga. Taasesitus ja algpõhjuse valmimine on väravad, mitte head kavatsused, ning suundumused lähtetaseme suhtes juhivad, kuhu investeerite tööriistadesse, koolitusse ja jälgitavusse.
- **Tase 5, orkestreerimine:** silumine on õpetatav oskus, mis on lõimitud kvaliteedi (peatükk 2.11) ja intsidentide haldamisega (peatükk 9.3), ning kogu tsükkel kohaneb pidevalt. Jälgitavus on sisse kavandatud, nii et enamik tootmisvigu on diagnoositav ilma silurita, iga lahendatud viga tugevdab regressioonikomplekti ja algpõhjuse leiud toidavad varasemat tuvastamist, nii et defektiklasse ennetatakse, mitte diagnoosita uuesti. Organisatsioon tasakaalustab pingutust süsteemide ja rikkerežiimide arenedes ning korduvate defektide määr langeb pidevalt.

## Arutelumõtted

1. Mis osa hiljutistest vigadest taasesitati usaldusväärselt enne, kui keegi koodi muutis, ja mida see osa meetodi kohta ütleb?
2. Kui ilmneb taandareng, kas meeskond haarab poolitamise järele või loeb koodi käsitsi, kuni keegi märkab?
3. Kui diagnoositav on teie tootmissüsteem täna ja mida annaksite, et oleks jäädvustatud juba juhtunud rikke kohta?
4. Kas parandused tarnitakse järjepidevalt läbikukkunud-siis-läbinud testiga ja kui ei, kus see distsipliin laguneb?
5. Kuidas käsitlete ebastabiilseid teste: silute mittedeterminismi või katate selle korduskatsetega?
6. Kas silumist õpetatakse uutele inseneridele teadlikult või jäetakse nad pärimust osmoosi teel imendama?

## Põhijäreldused

- Silumine on hüpoteesi testimine: taasesitage usaldusväärselt, lugege veateadet ja virnajälge, siis isoleerige kahendotsingu ja poolitamisega, mitte skaneerides.
- Taandage rike minimaalse taasesitatava näiteni, kasutades suurte sisendite puhul delta-silumist, sest iga eemaldatud element on välistatud põhjus.
- Sobitage tööriist veaga: instrumenteerimine ja jälitamine tootmisele ja hajussüsteemidele (peatükk 9.2), interaktiivsed silurid kohalikuks uurimiseks.
- Kirjutage viga tabav läbikukkuv test enne parandamist, et parandus oleks tõestatud ja defekt lõplikult valvatud (peatükk 2.4).
- Leidke ja eemaldage algpõhjus, pidage süüdistustevabu intsidendijärgseid ülevaatusi (peatükk 9.3) ning käsitlege silumist õpitava oskusena, mitte pärimusena.
- Muutke üht asja korraga; haavlipüssimuudatused ja sümptomi lapid hävitavad tõendid ja kutsuvad vea tagasi.

## Viited ja lisalugemine

- David J. Agans, *Debugging: The 9 Indispensable Rules for Finding Even the Most Elusive Software and Hardware Problems*
- Andreas Zeller, *Why Programs Fail: A Guide to Systematic Debugging*
- Andreas Zeller ja Ralf Hildebrandt, „Simplifying and Isolating Failure-Inducing Input“ (delta-silumise algoritm)
- Brian W. Kernighan ja Rob Pike, *The Practice of Programming* (silumise peatükk)
- Andrew Hunt ja David Thomas, *The Pragmatic Programmer* (silumise ja väidete peatükid)
- Steve McConnell, *Code Complete: A Practical Handbook of Software Construction* (silumise peatükk)
- John Regehr, „Reducers Are Fuzzers“ ja sellega seotud kirjutised testjuhtumite taandamisest
- Charity Majors, Liz Fong-Jones ja George Miranda, *Observability Engineering* (tootmise silumine suure kardinaalsusega telemeetria ja jälitamisega)
- Betsy Beyer, Chris Jones, Jennifer Petoff ja Niall Richard Murphy (toim), *Site Reliability Engineering* (süüdistustevabad intsidendijärgsed ülevaatused ja tootmise silumine)
