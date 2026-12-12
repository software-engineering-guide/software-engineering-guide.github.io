# 4.1 Turbe alused ja kultuur

## Ülevaade ja motivatsioon

Turve ei ole funktsioon, mille lõpus külge kruvite, ega ühe spetsialiseeritud meeskonna töö, mis istub inseneeriast eraldi. Suures organisatsioonis on turve omadus sellest, kuidas kogu süsteem kavandatakse, ehitatakse, käitatakse ja valitsetakse. Kui tuhanded insenerid tarnivad koodi üle sadade teenuste, otsustab nõrgim lüli, kui suurt kahju intsident teha võib. Üksainus valesti seadistatud salvestusämber, paigata jäetud sõltuvus või ülemäära privilegeeritud teenusekonto võib paljastada miljoneid kirjeid. Alused ja kultuur on see, mis hoiab seda mastaabis juhtumast.

Ettevõtete jaoks on panused rahalised ja maineloomulised: rikkumiskulud, regulatiivsed trahvid, kaotatud kliendid ja langenud väärtus. Riigi jaoks ulatuvad need riigi julgeoleku, avaliku usalduse ja oluliste teenuste järjepidevuseni. Mõlemal juhul kehtib kõva tõde: te ei saa turvet jõustada ainult kontrollide ja väravatega. See peab olema töö tegijate poolt omaks võetud. Kultuur, kus insenerid mõistavad ohte, tunnevad vastutust ja saavad tasu muredest teatamise eest, annab palju paremaid tulemusi kui see, mis toetub ülekoormatud turbemeeskonnale väravavahi rollis.

See peatükk esitab mõtteviisid ja kultuuripraktikad, mis toetavad iga teist selle juhendi turbepeatükki. See käsitleb turbe muutmist kõigi tööks, [ohumodelleerimist](https://en.wikipedia.org/wiki/Threat_model), turvalist arenduse elutsüklit, aluseks olevaid arhitektuuriprintsiipe nagu [sügavuti kaitse](https://en.wikipedia.org/wiki/Defense_in_depth_(computing)) ja [nullusaldus](https://en.wikipedia.org/wiki/Zero_trust_security_model), ning seda, kuidas prioriseerida turbetööd päris riski, mitte hirmu või moe järgi.

*Vt ka:* peatükk 4.2 (rakenduse turve), peatükk 4.3 (taristu ja pilveturve), peatükk 4.4 (turvaoperatsioonid) ja peatükk 4.6 (vastavus ja valitsemine) toetuvad nendele alustele.

## Põhiprintsiibid

- **Turve on kõigi töö.** Iga insener, tootejuht ja operaator omab selle turvet, mida nad ehitavad. Turbemeeskond võimaldab, nõustab ja auditeerib; see ei tee ega saa teha tööd üksi.
- **Eeldage rikkumist.** Kavandage nii, nagu oleksid ründajad juba sees. Minimeerige, milleni kompromiteeritud komponent jõuab.
- **Sügavuti kaitse.** Ükski üksik kontroll ei ole piisav. Kihistage sõltumatuid kontrolle, nii et ühe rike ei tähenda kõigi riket.
- **[Vähimad õigused](https://en.wikipedia.org/wiki/Principle_of_least_privilege).** Andke minimaalne vajalik juurdepääs minimaalseks ajaks ja tühistage see automaatselt, kui seda enam ei vajata.
- **Nihutage vasakule.** Leidke ja parandage probleemid võimalikult vara, kui nende kõrvaldamine on odavaim.
- **Riskipõhine prioriseerimine.** Kulutage vaeva seal, kus tõenäosuse ja mõju kombinatsioon on kõrgeim, juhindudes CIA kolmikust (konfidentsiaalsus, terviklus ja kättesaadavus), mitte sellest, mis sel nädalal uudistesse jõudis.
- **Süüdistamatu õppimine.** Käsitlege turbeintsidente ja napilt möödaminekuid õppimisvõimalustena, mitte karistuse põhjustena.

## Soovitused

### Looge turbemeistrite programm

Põimige igasse inseneerimeeskonda määratud turbemeister (security champion). Meistrid ei ole täiskohaga turbespetsialistid. Nad on insenerid lisakoolituse ja otsejoonega keskse turbemeeskonnani. Nad vaatavad üle kavandeid, sorteerivad leide, vastavad meeskonnakaaslaste küsimustele ja kannavad turbekonteksti planeerimisse. See skaleerib turbeteadmisi üle organisatsiooni ilma iga meeskonna jaoks spetsialisti palkamata ja loob usaldust, sest nõu tuleb võrdselt, kes koodibaasi tegelikult tunneb.

Andke meistritele päris tuge: korrapärane foorum õpitu jagamiseks, eelarve koolituseks ja konverentsideks, tunnustus tulemusülevaatustes ja tarnekohustustest välja raiutud aeg. Meistrite programm, mis eksisteerib ainult paberil, ei tooda midagi.

### Harjutage ohumodelleerimist rutiinselt

Ohumodelleerimine on distsiplineeritud harjumus küsida „mis võib valesti minna?“ enne ehitamist. Tehke seda uute teenuste, suurte funktsioonide ja iga usalduspiiride muudatuse jaoks. Hoidke see piisavalt kerge, et see tegelikult sageli toimub.

- **[STRIDE](https://en.wikipedia.org/wiki/STRIDE_model)** on praktiline kontrollnimekiri, mis on kaardistatud turbeomadustele: Spoofing (võltsimine, autentimine), Tampering (rikkumine, terviklus), Repudiation (äraütlemine, äraütlematus), Information disclosure (teabe avalikustamine, konfidentsiaalsus), Denial of service (teenusetõkestus, kättesaadavus) ja Elevation of privilege (õiguste tõstmine, autoriseerimine). Käige läbi iga andmevoog ja küsige, kuidas iga kategooria seal kehtib.
- **PASTA** (Process for Attack Simulation and Threat Analysis) on raskem riskikeskne seitsmeetapiline meetod, mis seob tehnilised ohud äritulemusega; kasutage seda suure väärtusega süsteemide jaoks.
- **[Ründepuud](https://en.wikipedia.org/wiki/Attack_tree)** lahutavad eesmärgi („varastada kliendiandmed“) harunevateks sammudeks, mida ründaja astuks, aidates teil teid leida ja kärpida.

Hoidke ohumudelid elavate dokumentidena koodi kõrval ja vaadake need üle, kui arhitektuur muutub.

### Ehitage turvaline tarkvaraarenduse elutsükkel

Põimige turve igasse faasi, mitte käsitlege seda lõpliku väravana:

- **Nõuded:** koguge turbe- ja privaatsusnõuded funktsionaalsete kõrvale.
- **Kavand:** modelleerige ohte ja vaadake üle usalduspiirid.
- **Teostus:** jõustage turvalise kodeerimise standardid, koodiülevaade ja kommiti-eelne saladuste skannimine.
- **Testimine:** käitage torustikus [SAST](https://en.wikipedia.org/wiki/Static_application_security_testing) (staatiline rakenduse turbetestimine), [DAST](https://en.wikipedia.org/wiki/Dynamic_application_security_testing) (dünaamiline rakenduse turbetestimine) ja sõltuvuste skannimist (vt peatükk 4.4).
- **Väljalase:** kontrollige päritolu, allkirjastage artefaktid ja kontrollige konfiguratsiooni.
- **Käitamine:** jälgige, paigake ja reageerige.

Vasakule nihutamise mõte ei ole kuhjata kogu töö varasemaks ja inseneridele üle jõu käivaks. See on püüda defekte, mida on palju odavam vara parandada.

### Võtke kasutusele nullusalduse arhitektuuri põhimõtted

Traditsiooniline perimeetri turve eeldab, et kõik võrgu sees on usaldusväärne. See eeldus ebaõnnestub hetkel, kui ründaja saab jalgealuse. Nullusaldus asendab kaudse võrgu usalduse selgesõnalise pideva kontrolliga: autentige ja autoriseerige iga päring identiteedi, seadme hoiaku ja konteksti põhjal, olenemata sellest, kust see võrgus tuleb. Kombineerige tugev identiteet, vähimate õiguste autoriseerimine, mikrosegmenteerimine ja [krüpteerimine](https://en.wikipedia.org/wiki/Encryption) kõikjal. Nullusaldus on teekond, mitte toode, seega lähenege sellele samm-sammult.

### Prioriseerige riski järgi CIA kolmiku abil

Raamistage iga vara ja kontroll **konfidentsiaalsuse**, **tervikluse** ja **kättesaadavuse** ümber. Kõik andmed ei vaja sama kaitset: avalik turundusleht ja terviseandmete andmebaas on konfidentsiaalsusvajaduselt metsikult erinevad. Klassifitseerige oma varad, hinnake kompromiteerimise tõenäosust ja mõju ning suunake napp turbevaev kõrgeima riskiga kombinatsioonidele. Kirjutage oma riskiotsused üles, et teised saaksid neid hiljem üle vaadata ja kaitsta.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Keskne turbemeeskond omab kogu turvet | Sügav ekspertiis, ühtlased standardid | Kitsaskoht, insenerid kaotavad kaasatuse, ei skaleeru |
| Hajutatud turve (meistrid) | Skaleerub, loob omandi, kiirem tagasiside | Nõuab investeeringut, ebaühtlane oskus, vajab koordineerimist |
| Raske etteantud ohumodelleerimine kõigele | Põhjalik, püüab kavandivigu | Aeglustab tarnet, võib muutuda märkeruudu täitmiseks |
| Kerge riskile suunatud ohumodelleerimine | Kiire, keskendunud olulisele | Võib mööda lasta ohud „madala riskiga“ süsteemides |
| Ranged väravad, mis blokeerivad väljalaskeid | Jõustab vastavuse | Hõõrdumine, stimuleerib kõrvalepõikeid |

Keskne pinge on kiiruse ja kindlustunde vahel. Kaldute liiga kaugele väravate ja kesksete kontrollide poole ning loote hõõrdumist, mille ümber insenerid teed leiavad, kasvatades varjuIT-d ja pahameelt. Kaldute liiga kaugele autonoomia poole ilma toeta ja saate ebajärjekindla auditeerimata turbe. Jätkusuutlik vastus on tugev kultuur toetavate piiretega: automatiseeritud, kus saate, inimlik, kus on vaja otsustusvõimet, ja alati selgitatud, mitte lihtsalt peale surutud.

## Küsimused meeskonnaga arutamiseks

1. **Millised teie süsteemid väärivad raskekaalulist ohumodelleerimist ja kes otsustab taseme?** Suures varas ei saa te käitada seitsmeetapilist PASTA analüüsi igal teenusel, seega vajate selgesõnalist reeglit selle kohta, millal 30-minutiline STRIDE läbikäik piisab ja millal suure väärtusega süsteem väärib sügavat äritulemusest juhitud modelleerimist. Ankurdage otsus oma CIA klassifikatsioonis: süsteemid, mis hoiavad reguleeritud kirjeid, maksevooge või autentimisloogikat, asuvad tipus ja avalik turundusleht mitte. Ettevõtte ja riigi töö puhul küsib audiitor, miks antud süsteemi modelleeriti nii, nagu seda tehti, seega kirjutage tasemestamise kriteeriumid üles ja nimetage omanik, kes neid rakendab. Tooge koosolekule oma praegune varade klassifikatsioon ja nimekiri teenustest ilma ohumudelita, sest lõhe nende vahel on teie tegelik risk. Kui te ei saa latis kokku leppida, langete vaikimisi kõike kergelt modelleerima või midagi sügavalt ning mõlemad jätavad teid hätta.

2. **Kui turbemeister ja tarnetähtaeg põrkuvad, kes saab väljalaske tegelikult peatada?** Meistrite programm muudab tulemusi ainult siis, kui meister kannab päris volitust, mitte ainult lisakoolitust ja häid kavatsusi. Otsustage ette, kas meister võib tarnimise blokeerida, kas ta eskaleerib kesksele AppSec meeskonnale ja millise raskusega leid õigustab tarne peatamist versus selle jälgimist. See loeb kõige rohkem surve all, kui tootejuht tahab nädal enne käivitamist kavandivea tühistada, mis on täpselt siis, kui lahendamata vead on kõige kallimad parandada. Tooge hiljutine näide, kus turbemure kohtus tähtajaga, ja jälgige, kes otsustas ja kuidas, sest see lugu paljastab teie tegeliku eskalatsiooniraja. Kui aus vastus on, et tarne võidab alati, on teie meistrid dekoratiivsed ja peaksite stiimuli parandama enne rohkemate lisamist.

3. **Mida „eeldage rikkumist“ teie järgmises kavandiülevaatuses konkreetselt muudab?** Printsiibiga on lihtne nõustuda ja raske seda opereerida, seega siduge see konkreetsete kohustustega: milliseid usalduspiire pingutate, kuhu lisate mikrosegmenteerimist ja kuidas kahandate seda, milleni üksik kompromiteeritud teenusekonto jõuab. Suure meeskonna jaoks on tasu kahjustusulatuse vähendamine, nii et ründaja, kes maandub ühes teenuses, ei saa pöörduda selle taga olevasse andmehoidlasse. Ettevõtte ja riigi keskkondades kujundab see ka teie vähimate õiguste ja lühiealiste mandaatide otsuseid, mida on odav sisse kavandada ja valus järelpaigaldada. Tooge üks päris teenusediagramm ja küsige, mida ründaja teeb pärast veebikihi omamist, seejärel võtke sel kvartalil kaks tõkestusmuudatust. Ebamäärane nõustumine, et rikkumised juhtuvad, on väärtusetu, kui see ei liiguta luba, võrgureeglit ega mandaadi eluiga.

4. **Kuidas te teate, et teie turbekultuur tegelikult paraneb, ja millist mõõdikut kaitseksite juhatuse ees?** Koolituse läbimise määrad ja piletite arvud on kerged koguda ja peaaegu kasutud, sest need mõõdavad tegevust, mitte riski vähenemist, ning suur organisatsioon upub neisse. Valige tulemusmõõdikud, mille peale tegelikult eelarvet panustaksite: kõrge raskusastmega leidude parandamise mediaanaeg, teenuste osa, millel on kehtiv ohumudel, intsidentide osa, mis tabati enne tootmist, ja enda teatatud napilt möödaminekute määr, mis peaks usalduse kasvades tõusma, mitte langema. Konkureeriv kaalutlus on, et iga hea mõõdikut saab mängida, seega siduge igaüks vastumõõdikuga ja vaadake trendi, mitte hetktõmmist. Tooge oma praegune armatuurlaud ja küsige, millised numbrid muutuksid, kui turve tõesti halveneks; need, mis ei muutuks, on dekoratsioon. Ettevõtte ja riigi keskkondades küsib reguleerija või auditikomitee tõendeid, et kontrollid töötavad, seega valige mõõdikud, mida saate kontrolli all kaitsta, mitte need, mis lihtsalt näevad rohelised välja.

5. **Mis täpselt juhtub järgmisel korral, kui insener teatab veast, ja kas teie protsess on süüdistamatu praktikas või ainult slaidil?** Süüdistamatu õppimine on printsiip, mida kõige sagedamini kuulutatakse ja kõige harvemini elatakse, sest esimene tõsine intsident proovib, kas juhtkond seda tõesti mõtleb. Otsustage ette, kuidas eraldate vastutuse probleemi parandamise eest karistusest selle põhjustamise eest ja kes juhib intsidendijärgse ülevaatuse, et see jääks rikutud süsteemide, mitte nimetatud isikute kohta. Pinge on päris: sidusrühmad tahavad, et keegi vastutaks, ometi garanteerib teataja karistamine, et järgmine viga jääb varjatuks, kuni sellest saab rikkumine. Tooge oma kaks viimast intsidendiülevaatust ja kontrollige, kas need süüdistasid inimest või kontrolli ning kas insener, kes häirekella lõi, sai tänu või vaikselt kõrvale tõrjuti. Riigi ja reguleeritud ettevõtete jaoks tõstavad kohustuslikud rikkumisteatamise reeglid panuseid veelgi, sest kultuur, mis peidab vigu, jätab mööda ka teatamise tähtaegu, mis kannavad õiguslikke trahve.

6. **Kes omab teie vasakule nihutatud tööriistade hõõrdumist ja kas te ostate, ehitate või upute neisse?** Automatiseeritud staatiline ja dünaamiline analüüs, sõltuvuste skannimine ja saladuste skannimine on turvalise arenduse elutsükli selgroog, kuid torustik, mis ujutab inseneridele üle valepositiivsetega, õpetab neid turbeväljundit ignoreerima, mis on hullem kui skannimise puudumine. Otsustage, kes tööriistu häälestab, kes leide sorteerib ja kas ostate integreeritud platvormi või koostate avatud lähtekoodiga skannereid, mida peate seejärel ise hooldama. Konkureerivad kaalutlused on katvus versus müra ning kontroll versus kulu: odav skanner, mis hunti hüüab, põletab usalduse, mille turbemeistrite programm aastatega ehitas. Tooge oma praegune valepositiivsete määr, keskmine aeg, mida insenerid blokeeriva kontrolli peale ootavad, ja nimekiri meeskondadest, kes on vaikselt värava keelanud. Suurtes ettevõtetes ja riigis lisage hanke ja tööriistade laialivalgumise nurk, sest kümme meeskonda, kes iga ostab oma skanneri, toodavad ebajärjekindlat katvust, mida ükski audiitor ühtlustada ei suuda.

## Sektori vaade

**Idufirma.** Ilma turbemeeskonna ja väikese varuga on kultuur teie ainus taskukohane kontroll. Tehke 30-minutiline ohumodelleerimise tahvlisessioon harjumuseks enne iga funktsiooni, mis puudutab autentimist või makseid, lülitage vähimad õigused ja MFA kõikjal sisse, sest need ei maksa midagi, ning hoidke süüdistamatut kanalit, kus igaüks võib muret tõstatada. Jätke raske protsess ja tööriistad vahele; asutajainsenerid ei suuda neid hooldada ja distsipliin, mille nüüd ehitate, on see, mis laseb ettevõttekostjatel teid hiljem usaldada.

**Väikeettevõte.** Teil pole pühendatud turbespetsialisti ja eelarve on kitsas, seega toetuge juba ostetud tööriistade turvalistele vaikeväärtustele, mitte püstitage oma torustikku. Eelistage hallatud platvorme, mis jõustavad MFA, paikamise ja vähimad õigused teie eest, ning käsitlege turvet andmehügieeni küsimusena: teadke, milliseid tundlikke andmeid hoiate ja kes neile ligi pääseb. Kui peate valima ehitamise ja ostmise vahel, ostke, sest hallatud kontroll, mida hoiate ajakohasena, võidab eritellimusliku, mille laseb laguneda.

**Suurettevõte.** Sadade teenuste ja tuhandete inseneride mastaabis on väljakutse järjepidevus ja valitsemine paljude meeskondade üle. Käitage turbemeistrite programmi, standardiseerige CIA klassifikatsiooniga seotud ohumodelleerimise tasemed ning pakkuge sillutatud tee malle ja automatiseeritud torustikukontrolle, et iga meeskond pärib head vaikeväärtused. Jälgige parandamise ja katvuse mõõdikuid lähtetasemete suhtes ning hoidke auditirada, mis näitab, miks iga süsteemi modelleeriti ja kontrolliti nii, nagu seda tehti.

**Riigisektor.** Hankereeglid, läbipaistvuskohustused ja avalik vastutus kujundavad iga valiku. Nullusalduse põhimõtted ja lühiealised mandaadid on sageli täitevpoliitikaga kohustuslikud ja peate suutma näidata audiitorile dokumenteeritud riskipõhist põhjendust selle kohta, kuhu kõvendamise eelarve läks. Prioriseerige kõigepealt süsteemid, mis hoiavad kõige tundlikumaid kodanike kirjeid, avaldage kaitsemeetmed seal, kus avalikkusel on õigus teada, ning nõudke tarnijatelt piirangute avalikustamist, mitte aktsepteerige läbipaistmatuid mustaid kaste.

## Näited

**Idufirma.** Kümne inimesega idufirmal pole turbemeeskonda ega eelarvet selle jaoks, seega teevad kaks asutajainseneri ohumodelleerimise 30-minutiliseks tahvlisessiooniks harjumuseks enne iga funktsiooni, mis puudutab autentimist või makseid, küsides, mis võib valesti minna ja kes seda tahaks. Nad võtavad kasutusele mõned alusharjumused, mis ei maksa midagi: vähimad õigused igal pilveolel, MFA igal kontol ja süüdistamatu kanal, kus igaüks võib muret tõstatada ilma süüdistuse hirmuta. Kui nad hiljem tõstavad vooru ja ettevõttekostjad küsivad, kuidas nad turvet käsitlevad, laseb see varajane kultuur neil ausalt vastata, mitte kiirustada seda välja mõtlema.

**Suurettevõte.** Ülemaailmne pank 6000 inseneriga käitab turbemeistrite programmi ühe koolitatud meistriga squadi kohta. Meistrid osalevad igakuisel gildil, läbivad kvartaalset koolitust ja juhivad iga uue teenuse ohumodelleerimist STRIDE abil. Keskne AppSec meeskond hoiab sillutatud tee malle ja automatiseeritud torustikukontrolle. Kahe aasta jooksul langes kõrge raskusastmega leidude parandamise mediaanaeg 45 päevalt 9-le ning kavandietapi ohumodelleerimine püüdis makse-API-s autoriseerimisvea kinni enne tootmisse jõudmist, vältides tõenäolist teatatavat intsidenti.

**Riigisektor.** Riiklik maksuamet, mis moderniseerib pärandsüsteeme, võtab kasutusele täitevpoliitikaga kohustuslikud nullusalduse põhimõtted. Iga sisemine teenusekutse autenditakse lühiealiste mandaatidega ja autoriseeritakse päringu kaupa; võrgusegmendid ei anna enam usaldust. Amet modelleerib iga kodanikule suunatud teenuse ohte ründepuude vastu, mille juured on „väljavõtta maksumaksja kirjed“ ja „muuta esitust“. CIA mõjutasemetega joondatud riskipõhine prioriseerimine suunab kõvendamise eelarve kõigepealt süsteemidele, mis hoiavad kõige tundlikumaid kirjeid.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Turbekultuuri ehitamise kulu on päris: meistrite aeg, koolitus, tööriistad ja ohumodelleerimise ning ülevaatuste tagasihoidlik takistus. Kuid see kulu on väike võrreldes selle mittetegemise kuluga. Keskmine suur andmerikkumine läheb miljonitesse, kui lugeda uurimine, teavitamine, parandamine, regulatiivsed trahvid, õiguslik risk ja kaotatud äri. Riigi rikkumised lisavad missiooni häiringu ja avaliku usalduse erosiooni, mida ükski arve täielikult ei hõlma.

Turbeinvesteeringu tulu tuleb kolmest kohast: **välditud intsidendid** (rikkumine, mis kunagi ei juhtu), **vähenenud parandamiskulu** (kavandiajal parandatud defektid maksavad murdosa sellest, mis tootmises parandatud) ja **kiirem tarne** (sillutatud teed ja automatiseeritud kontrollid laseb meeskondadel tarnida kindlalt, selle asemel et käsitsi ülevaatust oodata). Juhtumi esitamisel juhtkonnale raamistage turvet riskihaldusena hinnasildiga, mitte abstraktse heana. Näidake oodatavat kahju (tõenäosus korda mõju) peamiste riskide puhul, nende vähendamise kulu ja risk, mis ikkagi jääb. Juhid rahastavad riski vähendamist, mida nad saavad mõõta.

## Antimustrid ja lõksud

- **Turbeteater.** Kontrollid, mis näevad muljetavaldavad välja, kuid ei vähenda päris riski, võetud kasutusele auditi rahuldamiseks, mitte midagi kaitsmiseks.
- **Turbemeeskond väravana lõpus.** Kavandivigade avastamine nädal enne käivitamist, kui need on kõige kallimad parandada ja kõige tõenäolisemalt tühistatud.
- **Süüdistuskultuur.** Insenerile, kes teatab veast, karistuse määramine garanteerib, et järgmine viga jääb varjatuks.
- **Märkeruudu ohumodelleerimine.** Malli täitmine, mida keegi ei loe, tootes dokumente, mis on päris arhitektuurist lahutatud.
- **Ühe suurusega kõigile kontrollid.** Sama raske protsessi rakendamine avalikule veebilehele ja maksesüsteemile, raisates vaeva ja kasvatades pahameelt.
- **Hirmust juhitud prioriseerimine.** Selle haavatavuse jahtimine, mis uudistes trendib, mitte see, mis teie varasid tegelikult ohustab.
- **Meistrid ainult nime poolest.** Meistrite nimetamine ilma neile aega, koolitust või volitust andmata.

## Küpsusmudel

**Tase 1: algatamine.** Turve on reaktiivne ja tsentraliseeritud. Ülevaatused toimuvad hilja, kui üldse, ja ohumodelleerimist pole. Intsidendid juhivad ad hoc parandusi. Insenerid näevad turvet kellegi teise probleemina ja jagatud standardit pole.

**Tase 2: arendamine.** Turbemeeskond eksisteerib ja määratleb standardid, kuid praktika on meeskonniti ebajärjekindel. Mõnel suurel projektil toimub ohumodelleerimine ja teistel mitte. Põhikoolitus on saadaval. Turvet tajutakse endiselt väravana ja vasakule nihutamine on pigem püüdlus kui tegelikkus.

**Tase 3: standardimine.** Turbemeistrid on põimitud igasse meeskonda. Ohumodelleerimine on uute teenuste puhul rutiinne, tasemestatud CIA klassifikatsiooni järgi, ning turvaline arenduse elutsükkel on dokumenteeritud ja jõustatud kogu organisatsioonis. Riskipõhine prioriseerimine juhib tööd, turvalise kodeerimise standardid ja torustikukontrollid on vaikimisi sillutatud tee ning süüdistamatud intsidendijärgsed ülevaatused on norm.

**Tase 4: juhtimine.** Turbetulemusi mõõdetakse ja juhitakse lähtetasemete suhtes. Organisatsioon jälgib kõrge raskusastmega leidude parandamise mediaanaega, ohumudeli katvust, enne tootmist tabatud intsidentide osa ja napilt möödaminekutest teatamise määrasid, jaotatuna meeskonna kaupa. Meistrite volitus väljalase peatada on määratletud ja tegelikult kasutatud. Riskiotsused on kvantifitseeritud tõenäosus korda mõju, salvestatud ja üle vaadatud kindla rütmiga, nii et kontrollilüngad ilmnevad andmetena, mitte üllatustena.

**Tase 5: orkestreerimine.** Turve on tõesti kõigi töö ja lõimitud tarne, riski ja ärilise planeerimisega. Ohumodelleerimine ja turvaline kavand on harjumuslikud ja kerged ning nullusalduse põhimõtted on suuresti teostatud. Mõõdikud juhivad pidevat parandamist, organisatsioon õpib napilt möödaminekutest üle meeskondade ning kontrollid kohanduvad automaatselt, kui ohupilt ja arhitektuur muutuvad.

## Arutelumõtted

1. Kuidas mõõta, kas turbekultuur tegelikult paraneb, lisaks koolituse läbimiste lugemisele?
2. Kus on õige piir selle vahel, mida turbemeistrid käsitlevad, ja selle, mida keskne meeskond omab?
3. Kuidas hoida ohumodelleerimine väärtuslikuna, laskmata sellel muutuda bürokraatlikuks märkeruuduks?
4. Kas täielik nullusalduse arhitektuur on teie pärandvara jaoks realistlik ja kui ei, mis on pragmaatiline alamhulk?
5. Kuidas tuleks turbetööd prioriseerida funktsioonide tarnimise suhtes, kui mõlemad konkureerivad samade inseneride pärast?
6. Millised stiimulid tegelikult muudavad inseneride käitumist turbeomandi suunas?

## Põhijäreldused

- Turve on suurte organisatsioonide kultuuriomadus, mitte ühele meeskonnale delegeeritud ülesanne.
- Turbemeistrid skaleerivad ekspertiisi ja omandit üle inseneeria.
- Ohumodelleerimine (STRIDE, PASTA, ründepuud) toob kavandivead esile vara ja odavalt.
- Turvaline SDLC ja vasakule nihutamise mõtteviis püüavad defekte, kui need maksavad kõige vähem.
- Sügavuti kaitse, vähimad õigused ja nullusaldus on aluseks olevad arhitektuuriprintsiibid.
- CIA kolmik ja riskipõhine prioriseerimine suunavad napi vaeva sinna, kus see kõige rohkem loeb.
- Turbekultuuri ehitamise kulu on palju väiksem kui selle ennetatud rikkumiste kulu.

## Viited ja lisalugemine

- Adam Shostack, *Threat Modelling: Designing for Security*
- Ross Anderson, *Security Engineering: A Guide to Building Dependable Distributed Systems*
- Michael Howard ja Steve Lipner, *The Security Development Lifecycle*
- Betsy Beyer jt (Google), *Building Secure and Reliable Systems*
- National Institute of Standards and Technology, *SP 800-207: Zero Trust Architecture*
- National Institute of Standards and Technology, *Secure Software Development Framework (SSDF), SP 800-218*
- OWASP, *Threat Modelling* ja *Security Champions* juhised
