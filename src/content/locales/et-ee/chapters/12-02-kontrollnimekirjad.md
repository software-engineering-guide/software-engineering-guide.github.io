# 12.2 Kontrollnimekirjad

Need kontrollnimekirjad on praktilised, kasutusvalmid kiirviited. Kopeerige mis tahes kontrollnimekiri tõmbepäringu malli, wiki lehele, pileti või ülevaatuskoosoleku päevakorda ja kohandage punkte oma kontekstile. Käsitlege iga punkti millegina, mida inimene saab kontrollida ja millele vastata jah või ei. Kontrollnimekiri on mäluabi ja jagatud standard, mitte hinnangu asendaja; kustutage punktid, mis ei kehti, ja lisage punktid, mida teie valdkond nõuab.

Juhised nende heaks kasutamiseks:

- Hoidke kontrollnimekirjad piisavalt lühikesed, et inimesed need tegelikult lõpuni teeksid. Kui kontrollnimekirja rutiinselt vahele jäetakse, on see liiga pikk või liiga üldine.
- Automatiseerige iga punkt, mida masin saab kontrollida (vormindus, testid, skannid), et inimesed kulutaksid tähelepanu hinnangupunktidele.
- Versioonige oma kontrollnimekirju ja vaadake need perioodiliselt üle. Kontrollnimekiri, mis iial ei muutu, on tõenäoliselt kasutamata.
- Eristage blokeerivaid punkte nõuandvatest punktidest, kui eristus teie protsessile loeb.

## Koodiülevaatuse kontrollnimekiri

Ülevaatajale, kes uurib kellegi teise muudatust.

- [ ] Muudatus teeb seda, mida selle kirjeldus ja lingitud pilet ütlevad.
- [ ] Skoop on keskendunud ühele loogilisele küsimusele; mitteseotud muudatused on välja jagatud.
- [ ] Disain sobib olemasoleva arhitektuuriga ega too sisse hõlpsamini välditavat seotust.
- [ ] Servajuhtumid, veateed ja rikkerežiimid on käsitletud, mitte ainult õnnelik tee.
- [ ] Testid on olemas, sisukad ja ebaõnnestuksid, kui käitumine taandarenduks.
- [ ] Nimetamine, struktuur ja kommentaarid teevad koodi tulevasele lugejale arusaadavaks.
- [ ] Saladusi, mandaate, žetoone ega isikuandmeid pole kinnitatud.
- [ ] Turvatundlik sisend on sobivalt valideeritud, kodeeritud või parametriseeritud.
- [ ] Avalikud liidesed, lepingud ja tagurpidi ühilduvus on säilitatud või tahtlikult versioonitud.
- [ ] Logimine, mõõdikud ja veaaruandlus on piisavad muudatuse tootmises käitamiseks.
- [ ] Dokumentatsioon, käsiraamatud ja konfiguratsioon on muudatusega kooskõlla uuendatud.
- [ ] Tagasiside on jagatud blokeerivateks probleemideks versus ettepanekuteks ja sõnastatud koodi kohta.

## Tõmbepäringu autori kontrollnimekiri

Autorile enne ülevaatuse taotlemist.

- [ ] Tõmbepäring on piisavalt väike ja keskendunud, et seda ühe istungiga hoolikalt üle vaadata.
- [ ] Kirjeldus ütleb, mis muutus, miks ja kuidas seda verifitseeriti.
- [ ] Lingitud pilet, probleem või disainidokument annab ülevaatajatele vajaliku konteksti.
- [ ] Kõik automatiseeritud kontrollid läbivad lokaalselt või CI-s (ehitus, lint, vormindus, testid, skannid).
- [ ] Uus ja muudetud käitumine on testidega kaetud.
- [ ] Mehaanilised refaktoreerimised on käitumismuudatustest eraldatud.
- [ ] Enesevaatlus on tehtud: olete oma erinevuse rida realt läbi lugenud.
- [ ] Silumiskoodi, kommenteeritud plokke, saladusi ega eksinud faile pole alles.
- [ ] Andmebaasimigratsioonid, funktsioonilipud ja konfiguratsioonimuudatused on dokumenteeritud ja tagasipööratavad.
- [ ] Murdvad muudatused on selgesõnaliselt esile toodud koos migratsiooniteega.
- [ ] Ekraanipildid, salvestused või näidisväljund on lisatud seal, kus need ülevaatust aitavad.
- [ ] Õiged ülevaatajad ja kõik nõutavad rollipõhised kinnitajad on taotletud.

## Valmisoleku määratlus

Jagatud standard, mida tööüksus peab täitma, enne kui seda peetakse lõpetatuks.

- [ ] Pileti vastuvõtukriteeriumid on kõik täidetud ja demonstreeritavad.
- [ ] Kood on kolleegide poolt üle vaadatud ja nõutavate ülevaatajate poolt kinnitatud.
- [ ] Automatiseeritud testid on kirjutatud, läbivad ja ühendatud muudatusega.
- [ ] Kood on ühendatud põhiharuga ja juurutub torustikus puhtalt.
- [ ] Kokkulepitud tõsiduslävendi teadaolevaid defekte pole lahtiseks jäetud.
- [ ] Dokumentatsioon, abitekst ja käsiraamatud on uuendatud.
- [ ] Jälgitavus on paigas: asjakohased logid, mõõdikud ja häired on olemas.
- [ ] Turvalisuse ja privaatsuse tagajärjed on kaalutud ja käsitletud.
- [ ] Muudatuse ligipääsetavusnõuded on täidetud, kus see on kasutajale suunatud.
- [ ] Funktsioonilipud on seadistatud ja väljalaskeplaan on kokku lepitud.
- [ ] Tooteomanik või sidusrühm on tulemuse vastu võtnud.
- [ ] Kõik järeltööd on jäädvustatud jälgitavate piletitena, mitte jäetud kaudseks.

## Tootmiskäivituse / käivitusvalmiduse kontrollnimekiri

Enne olulise muudatuse või uue teenuse tootmisse väljastamist.

- [ ] Väljalaskeplaan on dokumenteeritud, sealhulgas etapiviisilised või kanaarisammud ja edukriteeriumid.
- [ ] Tagasipööramisplaan on dokumenteeritud, testitud ja kiiresti teostatav.
- [ ] Võimekuse ja koormustestid näitavad, et süsteem vastab oodatud ja tippnõudlusele.
- [ ] Jälgimine, töölauad ja häired on enne käivitust töös ja valideeritud.
- [ ] Valvekate on ajastatud ja reageerijad tunnevad süsteemi.
- [ ] Käsiraamatud on olemas kõige tõenäolisemate rikke- ja operatiivstsenaariumide jaoks.
- [ ] Sõltuvused, integratsioonid ja kolmandad osapooled on kinnitatud valmis ja kiiruspiirangud mõistetud.
- [ ] Turvaülevaatus ja nõutavad kinnitused on tehtud.
- [ ] Andmemigratsioon, kui see on, on otsast otsani testitud verifitseeritud taganemisega.
- [ ] Funktsioonilipud lubavad muudatuse keelata ilma uuesti juurutamata.
- [ ] Juriidilised, privaatsuse ja vastavuse kinnitused on saadud, kus nõutav.
- [ ] Kommunikatsiooniplaan katab sidusrühmad, toe ja kliendid.
- [ ] Jätkamise-või-peatamise otsuse teevad nimetatud omanikud selgesõnaliste kriteeriumide alusel.

## Turvaülevaatuse / ohumudeli kontrollnimekiri

Muudatuse või süsteemi turvaseisundi hindamiseks.

- [ ] Usaldusepiirid ja andmevood on tuvastatud ja dokumenteeritud.
- [ ] Autentimine on jõustatud igas sisenemispunktis, mis seda nõuab.
- [ ] Autoriseerimiskontrollid jõustavad vähimaid õigusi iga toimingu ja ressursi jaoks.
- [ ] Kogu väline sisend on valideeritud ja väljund on kodeeritud selle sihtkoha jaoks.
- [ ] Saladusi hoitakse hallatavas varakambris, iial koodis või konfiguratsioonis, ja neid saab roteerida.
- [ ] Andmed on krüpteeritud edastamisel ja salvestatuna, nagu klassifikatsioon nõuab.
- [ ] Sõltuvused on skannitud teadaolevate nõrkuste suhtes ja hoitud ajakohasena.
- [ ] Süstimise, deserialiseerimise ja SSRF riskid on mitteusaldatava sisendi puhul leevendatud.
- [ ] Turvaoluliste sündmuste logimine toimub tundlikke andmeid salvestamata.
- [ ] Kiiruspiirangud, kvoodid ja kuritarvitamiskaitsed valvavad avatud lõpp-punkte.
- [ ] Veateated ei leki pinujälgi, sisemisi detaile ega tundlikku infot.
- [ ] STRIDE või sarnasega tuvastatud ohud on registreeritud leevenduste või aktsepteeritud riskiga.
- [ ] Turvatestimine (SAST, DAST või läbistustestimine) on planeeritud või tehtud.

## Privaatsuse ja andmekaitse (DPIA-laadne) kontrollnimekiri

Töötlemise jaoks, mis hõlmab isiku- või tundlikke andmeid.

- [ ] Kogutud isikuandmed on inventeeritud, klassifitseeritud ja vähendatud vajalikule.
- [ ] Iga töötlemise eesmärgi õiguslik alus või volitus on dokumenteeritud.
- [ ] Eesmärgi piirang on jõustatud: andmeid kasutatakse ainult väljendatud eesmärkidel.
- [ ] Säilitusperioodid on määratletud ja kustutamine või anonümiseerimine on automatiseeritud.
- [ ] Andmesubjekti õigusi (juurdepääs, parandamine, kustutamine, kaasaskantavus) saab täita.
- [ ] Nõusolek, kui sellele tuginetakse, on vabalt antud, konkreetne ja tühistatav.
- [ ] Kolmandad osapooled ja volitatud töötlejad on seotud piisavate andmekaitsetingimustega.
- [ ] Piiriülestel edastustel on sobiv õiguslik edastusmehhanism.
- [ ] Ligipääs isikuandmetele on piiratud, logitud ja üle vaadatud.
- [ ] Privaatsusriskid isikutele on hinnatud ning leevendatud või eskaleeritud.
- [ ] Andmerikkumiste tuvastamise ja teavitamise protsessid on määratletud.
- [ ] Sisseehitatud ja vaikimisi privaatsuse valikud on funktsiooni jaoks dokumenteeritud.
- [ ] Andmekaitseametnik või privaatsuse ülevaataja on kinnitanud, kus nõutav.

## Ligipääsetavuse (WCAG) kontrollnimekiri

Kasutajale suunatud liideste jaoks, joondatud WCAG põhimõtetega.

- [ ] Kogu sisu on ligipääsetav ja käsitsetav ainult klaviatuuriga.
- [ ] Fookuse järjekord on loogiline ja nähtav fookuseindikaator on olemas.
- [ ] Teksti värvikontrast vastab sihtsuhtele (tavaliselt 4,5:1 põhiteksti jaoks).
- [ ] Piltidel ja mitte-tekstilisel sisul on tähendusrikas alternatiivtekst.
- [ ] Vormiväljadel on seotud sildid ja selged veateated.
- [ ] Pealkirjad, orientiirid ja struktuur on semantiliselt märgistatud.
- [ ] Interaktiivsed komponendid avaldavad abitehnoloogiale õige nime, rolli ja oleku.
- [ ] Sisu voogab ümber ja jääb kasutatavaks 200% suumil ja väikestel ekraanidel.
- [ ] Ajapiirangud on kohandatavad ning liikumist või automaatesitatavat sisu saab peatada.
- [ ] Värv ei ole ainus teabe edastamise vahend.
- [ ] Meedial on subtiitrid ja, kus vaja, transkriptsioonid või helikirjeldus.
- [ ] Liidest on testitud ekraanilugejaga ja automatiseeritud ligipääsetavuse tööriistadega.

## API disaini ülevaatuse kontrollnimekiri

Enne API avaldamist või muutmist.

- [ ] Ressursside ja toimingute nimetamine on järjepidev ja ennustatav.
- [ ] Leping on spetsifitseeritud masinloetavas skeemis (näiteks OpenAPI).
- [ ] Versioonimisstrateegia on määratletud ja tagurpidi ühilduvus on säilitatud või hallatud.
- [ ] Lehitsemine, filtreerimine ja sortimine järgivad järjepidevaid konventsioone.
- [ ] Veavastused kasutavad järjepidevat struktuuri, koode ja tegutsemiskõlblikke teateid.
- [ ] Autentimine ja autoriseerimine on spetsifitseeritud iga toimingu jaoks.
- [ ] Sisendi valideerimine ja suurusepiirangud on määratletud ja jõustatud.
- [ ] Idempotentsus on määratletud toimingute jaoks, kus kordusi oodatakse.
- [ ] Kiiruspiirangud, kvoodid ja piiramiskäitumine on dokumenteeritud.
- [ ] Ajalõpud, kordusproovid ja rikkesemantika on klientidele selged.
- [ ] Tundlike andmete avaldamine vastustes on minimeeritud ja põhjendatud.
- [ ] Dokumentatsioon sisaldab näiteid iga toimingu ja veajuhtumi kohta.
- [ ] Aegumispoliitika ja kasutuselt kõrvaldamise ajakavad on määratletud.

## Arhitektuuriotsuse (ADR) ülevaatuse kontrollnimekiri

Kavandatud arhitektuuriotsuse kirje ülevaatamiseks.

- [ ] Kontekst ja lahendatav probleem on selgelt väljendatud.
- [ ] Otsus on üheselt väljendatud ühe valikuna.
- [ ] Vähemalt kaks realistlikku alternatiivi on kaalutud ja võrreldud.
- [ ] Tagajärjed, nii positiivsed kui negatiivsed, on dokumenteeritud.
- [ ] Mittefunktsionaalsed mõjud (jõudlus, turvalisus, kulu, käitatavus) on käsitletud.
- [ ] Otsus ühtib olemasolevate põhimõtete ja varasemate ADR-idega või asendab need selgesõnaliselt.
- [ ] Mõjutatud meeskondadega ja sidusrühmadega on konsulteeritud.
- [ ] Tagasipööratavus ja muutmise kulu on hinnatud.
- [ ] Eeldused ja piirangud on tehtud selgesõnaliseks.
- [ ] Staatus (kavandatud, vastu võetud, asendatud) on seatud ja dateeritud.
- [ ] Otsus on leitav ja lingitud asjakohastest süsteemidest.
- [ ] Kõik järgnevad tegevused või migratsioonid on jäädvustatud jälgitava tööna.

## Intsidendile reageerimise kontrollnimekiri

Aktiivse tootmisintsidendi ajal.

- [ ] Kuulutage intsident välja ja määrake üks intsidendi juht.
- [ ] Hinnake ja edastage tõsidus, ulatus ja mõju klientidele.
- [ ] Avage pühendatud suhtluskanal ja intsidendikirje.
- [ ] Määrake selged rollid: juht, suhtlusjuht ja operatsioonijuht.
- [ ] Prioriseerige leevendamist ja teenuse taastamist põhjuseanalüüsi ees.
- [ ] Postitage regulaarseid staatusuuendusi sidusrühmadele kindla tempoga.
- [ ] Jäädvustage sündmuste, toimingute ja otsuste ajajoon nende toimudes.
- [ ] Eskaleerige lisareageerijatele või müüjatele, kui vaja.
- [ ] Teavitage juriidilist, turvalisuse ja vastavuse osakonda, kui hõlmatud on andmed või regulatsioon.
- [ ] Verifitseerige parandus ja kinnitage, et süsteem on täielikult taastunud.
- [ ] Sulgege intsident ametlikult ja edastage lahendus.
- [ ] Ajastage süüdistuseta järelanalüüs enne, kui inimesed laiali lähevad.

## Järelanalüüsi kontrollnimekiri

Tagasivaatavaks ülevaatuseks pärast intsidenti.

- [ ] Ülevaatus on süüdistuseta ja keskendub süsteemidele ja kaasaaitavatele teguritele.
- [ ] Intsidendi faktiline, ajatempliga ajajoon on dokumenteeritud.
- [ ] Mõju klientidele ja ärile on kvantifitseeritud (kestus, ulatus, kulu).
- [ ] Tuvastamist on analüüsitud: kuidas ja millal probleemi märgati.
- [ ] Reageerimist on analüüsitud: mis aitas ja mis taastumist aeglustas.
- [ ] Kaasaaitavad põhjused on tuvastatud, mitte ainult üks algpõhjus.
- [ ] Mis läks hästi, on registreeritud, samuti mis läks halvasti.
- [ ] Tegevuspunktid on konkreetsed, omanikele määratud ja tähtaegadega.
- [ ] Tegevuspunktid käsitlevad ennetamist, tuvastamist ja leevendamist.
- [ ] Järgnevaid punkte jälgitakse lõpuni tavalises mahajäämuses.
- [ ] Järelanalüüs jagatakse laialdaselt, et teised saaksid sellest õppida.
- [ ] Süsteemseid mustreid intsidentide vahel vaadatakse perioodiliselt üle.

## Valvevalmiduse kontrollnimekiri

Enne kui keegi valvevahetuse võtab.

- [ ] Reageerijal on ligipääs kõigile vajalikele süsteemidele, töölaudadele ja tööriistadele.
- [ ] Häirestamine jõuab reageerijani usaldusväärselt ja on testitud.
- [ ] Eskaleerimisteed ja teisese valve kontaktid on teada ja ajakohased.
- [ ] Käsiraamatud on olemas kõige levinumate ja kõige tõsisemate häirete jaoks.
- [ ] Reageerija on lõpetanud nende süsteemide sisseelamise või kõrvalt jälgimise.
- [ ] Hiljutised muudatused, käimasolevad intsidendid ja teadaolevad probleemid on üle antud.
- [ ] Häirelävendid on häälestatud müra ja valelehekülgede minimeerimiseks.
- [ ] Reageerija teab, kuidas intsidenti välja kuulutada ja juhini jõuda.
- [ ] Ligipääs tootmisele on võimalik reageerija töökeskkonnast.
- [ ] Suhtluskanalid ja sidusrühmade kontaktid on dokumenteeritud.
- [ ] Valveajakava on avaldatud ja katvuses pole lünki.
- [ ] Valve hüvitis, ootused ja töökoormuse piirid on selged.

## SLO määratlemise kontrollnimekiri

Teenusetaseme eesmärgi määratlemisel.

- [ ] Kasutajareis või võimekus, mida SLO kaitseb, on selgelt tuvastatud.
- [ ] Teenusetaseme indikaatorid (SLI-d) on määratletud selgete, mõõdetavate suurustena.
- [ ] SLI-sid mõõdetakse võimaluse korral kasutaja vaatenurgast.
- [ ] Eesmärgi siht on seatud tasemele, mida kasutajad tegelikult vajavad, mitte 100%.
- [ ] Mõõtmisaken (näiteks veerev 28 päeva) on täpsustatud.
- [ ] Sihist tuletatud veaeelarve on arvutatud ja mõistetud.
- [ ] Poliitika määratleb, mis juhtub, kui veaeelarve on ammendatud.
- [ ] SLI-de andmeallikad on usaldusväärsed ja instrumenteeritud.
- [ ] Häirestamine on seotud kuluvuskiirusega, mitte ainult lävendi ületamistega.
- [ ] Omanikud ja sidusrühmad nõustuvad, et SLO on realistlik ja tähendusrikas.
- [ ] SLO on dokumenteeritud ja nähtav töölaual.
- [ ] Olemas on ajakava SLO-de ülevaatamiseks ja läbivaatamiseks, kui teenus areneb.

## CI/CD torustiku kontrollnimekiri

Pideva integreerimise ja tarne torustiku jaoks.

- [ ] Iga kinnitus käivitab automatiseeritud ehituse ja testitsükli.
- [ ] Torustik ebaõnnestub kiiresti ja raporteerib tulemused autoritele selgelt.
- [ ] Linting, vormindus ja staatiline analüüs jooksevad automaatselt.
- [ ] Üksus-, integratsiooni- ja asjakohased otsast-otsani testid jooksevad torustikus.
- [ ] Turva- ja sõltuvusskannimine jookseb igal ehitusel.
- [ ] Ehitusartefaktid on versioonitud, muutumatud ja salvestatud registrisse.
- [ ] Saladused süstitakse turvaliselt ja neid ei trükita iial logidesse.
- [ ] Juurutused on automatiseeritud ja korratavad keskkondade vahel.
- [ ] Juurutusstrateegia (kanaari, sinine-roheline, veerev) on määratletud ja kasutusel.
- [ ] Tagasipööramine on automatiseeritud või üks dokumenteeritud toiming.
- [ ] Torustiku õigused järgivad vähimaid õigusi ja on auditeeritavad.
- [ ] Torustiku konfiguratsioon on hoitud versioonihalduses koodina.
- [ ] Ehituse päritolu ja tarkvara komponentide nimekiri toodetakse, kus nõutav.

## Infrastruktuur-koodina ülevaatuse kontrollnimekiri

Koodina määratletud infrastruktuuri ülevaatamiseks.

- [ ] Muudatused on väljendatud täielikult koodis ja rakendatud torustiku kaudu.
- [ ] Plaan või kuivkäivituse väljund on enne rakendamist üle vaadatud.
- [ ] Olek on salvestatud turvaliselt lukustusega samaaegsete muudatuste vältimiseks.
- [ ] Ressursid järgivad nimetamise, sildistamise ja omandi konventsioone.
- [ ] Kasutatakse vähimate õigustega IAM rolle ja poliitikaid, kus võimalik ilma metamärkideta.
- [ ] Võrgu avatus on minimeeritud; soovimatut avalikku ligipääsu pole.
- [ ] Saladused ja tundlikud väärtused on viidatud varakambrist, mitte kõvasti kodeeritud.
- [ ] Krüpteerimine on lubatud salvestuse, andmebaaside ja edastuse jaoks.
- [ ] Muudatused on idempotentsed ja ohutud uuesti rakendada.
- [ ] Plahvatusraadius on mõistetud; hävitavad muudatused on esile toodud.
- [ ] Muudatuse kuluemõju on kaalutud.
- [ ] Moodulid on taaskasutatavad, versioonitud ja testitud.
- [ ] Triivi tuvastamine on paigas, et tabada kanaliväliseid muudatusi.

## Tehisintellekti/ML mudeli väljalaske kontrollnimekiri

Enne masinõppemudeli tootmisse väljastamist.

- [ ] Mudeli ettenähtud kasutus, skoop ja piirangud on dokumenteeritud.
- [ ] Treenimis- ja hindamisandmete päritolu, litsentsimine ja nõusolek on verifitseeritud.
- [ ] Andmed ja mudel on versioonitud ja reprodutseeritavad.
- [ ] Jõudlust hinnatakse esindavatel, tagasihoitud testandmetel.
- [ ] Õiglust ja kallutatust hinnatakse asjakohaste alamrühmade lõikes.
- [ ] Mudelit hinnatakse praeguse või lähtemudeli vastu.
- [ ] Rikkerežiimid, servajuhtumid ja jaotusest väljas käitumine on mõistetud.
- [ ] Ohutuse, väärkasutuse ja kahjuliku väljundi riskid on hinnatud ja leevendatud.
- [ ] Triivi, andmekvaliteedi ja jõudluse halvenemise jälgimine on paigas.
- [ ] Olemas on tagasipööramine või tagavara eelmisele mudelile või reeglipõhisele teele.
- [ ] Tagajärjekate otsuste jaoks on ette nähtud inimjärelevalve või edasikaebus.
- [ ] Privaatsusülevaatus katab treeningandmeid ning järeldamise sisendeid ja väljundeid.
- [ ] Mudelikaart või samaväärne dokumentatsioon on sidusrühmadele avaldatud.

## Andmetorustiku kvaliteedi kontrollnimekiri

Analüütikat või tooteid toitva andmetorustiku jaoks.

- [ ] Allikandmete skeemid on valideeritud ja skeemimuudatused tuvastatakse.
- [ ] Sissevõtt käsitleb hilinenud, dubleeritud ja järjekorrast väljas kirjeid õigesti.
- [ ] Andmekvaliteedi kontrollid (täielikkus, unikaalsus, vahemikud) jooksevad automaatselt.
- [ ] Ebaõnnestunud kirjed pannakse karantiini ja tuuakse nähtavale, mitte vaikselt ei visata ära.
- [ ] Teisendusi testitakse esindavate ja servajuhtumi sisenditega.
- [ ] Torustik on idempotentne ja ohutu pärast riket uuesti käivitada.
- [ ] Väljundite värskust ja latentsust jälgitakse ootuste vastu.
- [ ] Päritolu on dokumenteeritud, et tarbijad teaksid, kust andmed pärinevad.
- [ ] Isiku- ja tundlikud andmed on klassifitseeritud, maskeeritud või sobivalt piiratud.
- [ ] Tagantjärele täitmine ja ümbertöötlemine on toetatud ja dokumenteeritud.
- [ ] Häirestamine teavitab omanikke rikete ja kvaliteedirikkumiste kohta.
- [ ] Säilitus- ja kustutamispoliitikaid jõustatakse salvestatud andmetel.
- [ ] Allavoolu tarbijad ja SLA-d on dokumenteeritud.

## Avatud lähtekoodi vastuvõtu ja litsentsiülevaatuse kontrollnimekiri

Enne avatud lähtekoodiga komponendi kasutuselevõttu.

- [ ] Komponendi litsents on tuvastatud ja on heakskiidetud nimekirjas.
- [ ] Litsentsikohustused (viitamine, copyleft, teated) on mõistetud ja täidetud.
- [ ] Litsentsi ühilduvus teie levitusmudeliga on kinnitatud.
- [ ] Projekti hooldatakse aktiivselt ja sellel on terve kogukond.
- [ ] Teadaolevad nõrkused on kontrollitud ja versioon on ajakohane.
- [ ] Sõltuvus ja selle transitiivsed sõltuvused on inventeeritud.
- [ ] Turvaseisund ja varasem intsidendiajalugu on üle vaadatud.
- [ ] Komponent täidab päris vajaduse ilma olulise dubleerimiseta.
- [ ] Komponendi väljumiskulu ja asendatavus on kaalutud.
- [ ] Komponent on registreeritud tarkvara komponentide nimekirjas.
- [ ] Nimetatud omanik vastutab uuenduste ja nõuannete jälgimise eest.
- [ ] Tagasipanustamise ja sisemise hargnemise poliitikaid järgitakse, kui muudetakse.

## Müüja / kolmanda osapoole riski kontrollnimekiri

Enne välise müüja või teenuse kasutuselevõttu.

- [ ] Ärivajadus ja andmed, millele müüja ligi pääseb, on selgelt määratletud.
- [ ] Müüja turvaseisund on hinnatud (sertifikaadid, auditid, küsimustik).
- [ ] Andmetöötluse tingimused, omand ja kustutamine väljumisel on lepinguliselt selged.
- [ ] Müüja allvolitatud töötlejad ja andmeasukohad on avalikustatud ja vastuvõetavad.
- [ ] Vastavus asjakohastele regulatsioonidele on verifitseeritud.
- [ ] Tööaja, toe ja SLA kohustused on dokumenteeritud.
- [ ] Rikkumisest teavitamise kohustused ja ajakavad on lepingus.
- [ ] Ligipääs on piiratud vähimate õigustega ja tühistatav.
- [ ] Äritegevuse jätkuvus ja müüja rikke mõju on hinnatud.
- [ ] Olemas on väljumise ja andmemigratsiooni plaan lukustumise vältimiseks.
- [ ] Kulud, uuendustingimused ja hinnamuutuse klauslid on mõistetud.
- [ ] Müüja on lisatud riskiregistrisse ülevaatuskuupäevaga.

## Valitsuse vastavuse (ATO / FedRAMP-laadne) valmiduse kontrollnimekiri

Süsteemidele, mis nõuavad ametlikku tegutsemisluba.

- [ ] Süsteemi piir ja andmevood on määratletud ja diagrammitud.
- [ ] Andmed on kategoriseeritud mõjutaseme ja tundlikkuse järgi.
- [ ] Rakendatav kontrollide lähtetase on valitud ja kohandatud.
- [ ] Süsteemi turvaplaan dokumenteerib, kuidas iga kontrolli teostatakse.
- [ ] Kontrollid on teostatud, tõendatud ja plaaniga kaardistatud.
- [ ] Pidev jälgimine ja haavatavuste skannimine on töös.
- [ ] Tegevuse ja vahe-eesmärkide plaan jälgib lahtisi leide kuni parandamiseni.
- [ ] Ligipääsukontroll, auditilogimine ja identiteedihaldus vastavad nõuetele.
- [ ] Krüpteerimine kasutab heakskiidetud algoritme ja valideeritud mooduleid.
- [ ] Intsidendile reageerimise plaan on dokumenteeritud ja testitud.
- [ ] Hädaolukorra ja katastroofijärgse taastamise plaan on dokumenteeritud ja testitud.
- [ ] Kontrollide sõltumatu hindamine või audit on lõpetatud.
- [ ] Volitaval ametnikul on tegutsemisloa andmiseks vajalik riskihinnang.
- [ ] Uuestivolitamise käivitajad ja jooksev volitamise tempo on määratletud.
