# 5.7 Mobiilirakenduste arendus

## Ülevaade ja motivatsioon

[Mobiilirakenduste arendus](https://en.wikipedia.org/wiki/Mobile_app_development) on distsipliin ehitada tarkvara telefonidele ja tahvelarvutitele. Paljude inimeste jaoks on telefon nüüd peamine või ainus arvuti, mis neil on. See teeb mobiilirakendusest teie teenuse eesukse ja sageli pinna, kus kasutajad hindavad kogu teie organisatsiooni.

Mobiil on eraldi inseneerikeskkond, mitte veebi või töölaua väike versioon. Seade töötab taskus, akul, ühendustega, mis tulevad ja lähevad. Ekraanid on väikesed. Operatsioonisüsteem kontrollib, mida teie rakendus tohib teha. On kaks domineerivat platvormi (Apple'i [iOS](https://en.wikipedia.org/wiki/IOS) ja Google'i [Android](https://en.wikipedia.org/wiki/Android_%28operating_system%29)), igaühel oma keeled, disainireeglid ja pood. Te ei saa lihtsalt tarnida värskendust, millal soovite, sest pood vaatab selle enne üle ja kasutajad valivad, millal installida. See peatükk toetub esirakenduse inseneeriale (peatükk 5.6), UX-i alustele (peatükk 5.1) ja ligipääsetavusele (peatükk 5.3) ning tugineb rakenduse turbele (peatükk 4.2) ja CI/CD-le ning tarnele (peatükk 8.1).

Ettevõtte ja riigi asjakohasus on kõrge. Ettevõtted tarnivad klienditaotlusi ja sisemisi rakendusi oma töötajaskonnale, sageli hallatuna [mobiilseadmete halduse](https://en.wikipedia.org/wiki/Mobile_device_management) (MDM: tsentraalne tarkvara, mis konfigureerib ja turvab ettevõtte seadmeid) kaudu. Valitsused ehitavad kodanikele suunatud rakendusi toetuste, tervise, identiteedi ja maksete jaoks ning peavad teenindama kõiki, sealhulgas inimesi vanadel seadmetel ja aeglastel ühendustel, ligipääsetavuse seaduste all. Mõlemas keskkonnas on mobiil tõsine pikaealine kohustus, seega käsitlege seda sama rangusega nagu mis tahes muud tootmissüsteemi.

## Põhiprintsiibid

- Kavandage seadme jaoks: väike ekraan, aku ja võrk, mis tuleb ja läheb.
- Eeldage katkendlikku ühenduvust; töötage esmalt võrguühenduseta ja sünkroonige, kui saate.
- Austage iga platvormi disaini- ja interaktsioonikonventsioone.
- Te ei kontrolli väljalaske ajastust; pood ja kasutaja teevad seda.
- Killustatus on normaalne; toetage päris valikut seadmeid ja OS-i versioone.
- Salvestage andmeid seadmes turvaliselt, sest seadmed lähevad kaotsi ja varastatakse.
- Ligipääsetavus on nõue, mitte viimistlus.
- Valige oma ehitusviis rakenduse kogu elu jaoks, mitte ainult käivituspäeva jaoks.

## Soovitused

### Valige ehitusviis tahtlikult

On kolm laia lähenemist ja igaüks sobib erinevatele vajadustele.

[Natiivne arendus](https://en.wikipedia.org/wiki/Mobile_app_development) tähendab kirjutamist iga platvormi jaoks eraldi selle enda tööriistadega: Swift iOS-ile, Kotlin Androidile. Saate parima jõudluse, täielikuima juurdepääsu seadme funktsioonidele ja kõige ustavama platvormitunde, hinnaga, et ehitate ja hooldate kahte koodibaasi.

[Platvormideülesed raamistikud](https://en.wikipedia.org/wiki/Cross-platform_software) lasevad ühel koodibaasil sihtida mõlemat platvormi. [React Native](https://en.wikipedia.org/wiki/React_Native) kasutab JavaScripti ja renderdab päris natiivseid komponente. [Flutter](https://en.wikipedia.org/wiki/Flutter_%28software%29) kasutab Dart keelt ja joonistab oma vidinad. Need vähendavad dubleeritud vaeva ja võivad tarnet kiirendada, kuid lisavad sõltuvuse raamistiku tervisest ja võivad uusimatest platvormi funktsioonidest maha jääda.

[Progressiivne veebirakendus](https://en.wikipedia.org/wiki/Progressive_web_app) (PWA: veebileht, mida saab installida ja mis võib töötada võrguühenduseta) ei vaja poodi ja värskendub kohe, kuid selle ligipääs mõnele seadme funktsioonile on piiratud ja kohalolek avaekraanil nõrgem.

Valige vajalike seadmefunktsioonide, jõudlusprofiili, hoolduse horisondi, värbatavate oskuste ja vajaliku ulatuse põhjal. Kõrge jõudlusega tarbijarakendus võib õigustada natiivset. Sisu-ja-vormide rakendus väikese meeskonnaga võib hästi sobida platvormideülesega või PWA-ga.

### Järgige platvormi disainijuhiseid

Igal platvormil on avaldatud üksikasjalikud konventsioonid. Apple pakub [Human Interface Guidelines](https://en.wikipedia.org/wiki/Human_interface_guidelines)'it ja Google pakub [Material Designi](https://en.wikipedia.org/wiki/Material_Design). Need katavad navigatsiooni, žeste, tüpograafiat, vahesid ja süsteemi käitumisi. Nende järgimine teeb teie rakenduse tuttavaks, mis vähendab vaeva, mida kasutajad selle õppimisele kulutavad. Nende vastu võitlemine teeb rakenduse võõraks ja kohmakaks. Platvormideülene koodibaas peab ikkagi austama platvormipõhiseid konventsioone seal, kus need erinevad, mitte suruma ühe platvormi välimust teisele.

### Kavandage mobiilsete piirangute jaoks

Ehitage esmalt võrguühenduseta: laske põhiülesannetel töötada ilma ühenduseta, salvestage muudatused kohapeal ja sünkroonige, kui võrk naaseb. Käsitlege konflikte läbimõeldult, kui samad andmed muutuvad kahes kohas. Olge aku ja andmete suhtes kokkuhoidlik: koondage võrgukutseid, vältige pidevat asukoha- või taustatööd, tihendage koormusi ja austage kasutaja andmesäästu seadeid. Planeerige killustatuseks, ekraani suuruste, seadme võimsuse ja OS-i versioonide laiaks levikuks. Valige toetusvahemik päris kasutusandmete põhjal ja testige tagasihoidlikul riistvaral, mitte ainult lipulaevadel. Kavandage väikeste ekraanide jaoks selge hierarhia, suurte puutesihtide ja sisuga, mis kohandub erinevatele suurustele ja suundadele.

### Planeerige levitus, versioonimine ja värskendused

Avaldamine käib läbi [Apple App Store'i](https://en.wikipedia.org/wiki/App_Store_%28Apple%29) ja [Google Play](https://en.wikipedia.org/wiki/Google_Play), igaühel on ülevaatusprotsessid ja poliitikad, mis võivad väljalaset viivitada või tagasi lükata. Ehitage ülevaatusaeg oma ajakavasse ja lugege poliitikaid vara. Kuna kasutajad valivad, millal värskendada, on teil alati väljal korraga palju versioone. Hoidke oma rakendus vanemate klientidega tagasiühilduvana ja versioonige oma API-sid (peatükk 2.3), et vana rakendus jätkaks töötamist. Pakkuge viis nõuda värskendust, kui peate, näiteks sunnitud värskenduse viip, kui versioon on ebaturvaline või toetamata, ning kasutage seda napilt. Ettevõtted saavad ka sisemisi rakendusi levitada MDM-i või privaatsete kanalite kaudu, mitte avalike poodide kaudu.

### Kasutage tõuketeavitusi ja süvalinke hoolikalt

[Tõuketeavitused](https://en.wikipedia.org/wiki/Push_technology) lasevad teil jõuda kasutajateni, kui rakendus on suletud. Kasutage neid tõelise väärtuse jaoks, austage kasutaja nõusolekut ja platvormi õigusi ning vältige müra, sest inimesed keelavad teavitused rakendustelt, mis liiga kaugele lähevad. [Süvalingid](https://en.wikipedia.org/wiki/Deep_linking) saadavad kasutaja otse konkreetsele ekraanile lingist või teavitusest. Seadistage need nii, et link avab rakenduses õige koha ja langeb sujuvalt tagasi veebile, kui rakendust pole installitud.

### Turvake rakendus ja selle andmed

Käsitlege seadet kui usaldamatut ja võimalik, et kaotatut. Salvestage tundlikke andmeid platvormi turvalises hoidlas ([iOS Keychain](https://en.wikipedia.org/wiki/Keychain_%28software%29) või Android Keystore), mitte iial lihtsates failides. Pakkuge [biomeetrilist autentimist](https://en.wikipedia.org/wiki/Biometrics) (sõrmejälg või nägu) tundlike toimingute avamiseks, toetatuna pääsukoodiga. Kaaluge [sertifikaadi kinnitamist](https://en.wikipedia.org/wiki/Public_key_pinning) (kontrollimist, et server esitab oodatud sertifikaadi) kõrge väärtusega ühenduste jaoks ning planeerige nende sertifikaatide pööramist. Minimeerige, mida seadmes salvestate, kaitske saladusi ja järgige laiemaid juhiseid rakenduse turbes (peatükk 4.2).

### Ehitage päris testimis- ja tarnetorustik

Testige päris seadmetel, mitte ainult [emulaatoritel](https://en.wikipedia.org/wiki/Emulator) ja simulaatoritel, sest riistvara, sensorid ja jõudlus erinevad. Kasutage seadmelaborit või pilve seadmefarmi, et katta mudelite ja OS-i versioonide representatiivset levikut. Automatiseerige ehitused, testid, allkirjastamine ja poeesitus [pideva integreerimise ja tarne](https://en.wikipedia.org/wiki/CI/CD) (peatükk 8.1) kaudu, sealhulgas beetalevitus testijatele enne avalikku väljalaset. Allkirjastamisvõtmete ja poemandaatide turvaline haldamine on selle torustiku osa.

### Tehke ligipääsetavus nõudeks

Toetage iga platvormi ligipääsetavuse funktsioone: ekraanilugejad ([VoiceOver](https://en.wikipedia.org/wiki/VoiceOver) iOS-is, [TalkBack](https://en.wikipedia.org/wiki/Google_TalkBack) Androidis), dünaamiline teksti suurus, piisav värvikontrast ja suured puutesihid. Sildistage juhtelemendid, et abitehnoloogia saaks neid kirjeldada. Testige päris abivahenditega, mitte ainult automaatkontrollidega. Eriti riigi jaoks on ligipääsetavus õiguslik mandaat ja üksikasjad elavad ligipääsetavuse peatükis (peatükk 5.3).

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
|---|---|---|
| Natiivne (Swift, Kotlin) | Parim jõudlus, täielik seadmejuurdepääs, tõeline platvormitunne | Kaks koodibaasi, kõrgem kulu, rohkem töötajaid |
| React Native | Üks JavaScripti koodibaas, päris natiivsed komponendid, kiire iteratsioon | Raamistikusõltuvus, sillamise keerukus, funktsioonide mahajäämus |
| Flutter | Üks koodibaas, järjepidev UI, tugev jõudlus | Dart oskused on harvemad, suurem rakenduse suurus, oma vidinamudel |
| Progressiivne veebirakendus | Poodi pole, kohesed värskendused, üks veebikoodibaas | Piiratud seadmefunktsioonid, nõrgem kohalolek, platvormipiirangud |
| Sunnitud värskendused | Eemaldab ebaturvalised vanad versioonid kiiresti | Ärritab kasutajaid, kui üle kasutada; võib juurdepääsu blokeerida |
| Sertifikaadi kinnitamine | Tugev kaitse pealtkuulamise vastu | Läheb katki, kui sertifikaadid pöörduvad ilma rakenduse värskenduseta |

Korduv kompromiss on ulatus ja tarnekiirus versus sügavus ja ustavus. Natiivne annab rikkaliku ja ustavaima kogemuse, kuid maksab kõige rohkem ehitada ja hooldada. Platvormideülesed ja PWA lähenemised säästavad vaeva ja laiendavad ulatust, mõningase kuluga platvormitundele või seadmejuurdepääsule. Väikese meeskonna jaoks, kes tarnib vorme ja sisu, on koodibaasi jagamine sageli tark. Nõudliku tarbijarakenduse jaoks võib natiivne sügavus hinda väärt olla. Otsustage rakenduse kogu elu silmas pidades, mitte ainult käivitust.

## Küsimused meeskonnaga arutamiseks

1. **Kui kaua toetame vanu kliente väljal ja kas meie API on versioonitud, et need töötaksid edasi?** Kuna kasutajad valivad, millal värskendada, on teil alati installitud palju rakenduse versioone korraga ja taustamuudatus, mis eeldab, et kõik on ajakohased, katkestab vanemate klientide pika saba. Otsustage oma tagasiühilduvuse aken, versioonige oma API-sid, et vana rakendus jätkaks töötamist, ja hoidke haruharva kasutatavat sunnitud värskenduse teed versioonide jaoks, mis on tõesti ebaturvalised. See loeb nii riigi kodanikurakenduste kui ka ettevõtte töötajaskonna rakenduste jaoks, kus inimesed vanadel seadmetel ei saa või ei taha teie ajakava järgi uuendada. Tooge oma praegused versioonijaotuse andmed ja küsige, mis läheb katki vanimal päris kasutuses oleval kliendil. Kui te seda jaotust ei tea, instrumenteerige see enne oma järgmise katkestava muudatuse tarnimist.

2. **Milline on meie lävi tõuketeavituse saatmiseks ja kes otsustab, mis on kasutaja katkestamist väärt?** Tõuketeavitused jõuavad inimesteni, kui rakendus on suletud, mis teeb need võimsaks ja lihtsalt kuritarvitatavaks, ning kasutajad keelavad teavitused (või kustutavad rakenduse) toodetelt, mis liiga kaugele lähevad. Leppige kokku, mis loeb tõeliseks väärtuseks, kuidas kasutajad sagedust ja kanalit kontrollivad ja kuidas austate platvormi nõusolekut, mitte ei tüüta loa pärast. Ilma jagatud lävendita haarab iga meeskond, kellel on mõõdik täita, tõuke järele ja kogu kanal halveneb mürariks. Tooge viimase kuu teavitused, mille saatsite, ja küsige, mille eest kasutaja oleks teid tänanud. Kui enamik oli reklaamilised, karmistage poliitikat enne, kui loobumismäär seda teie eest teeb.

3. **Kas meie mobiilne tarnetorustik on päris, hõlmates allkirjastamist, seadmefarmi ja beetalevitust, või on väljalase stressirohke käsitsi kiirustamine?** Mobiil lisab ohte, mida veebis pole: poe ülevaatus võib väljalaset viivitada või tagasi lükata, allkirjastamisvõtmeid ja poemandaate tuleb turvaliselt käsitleda ning riistvara ja sensorid erinevad piisavalt, et emulaatorid peidavad päris probleeme. Ehituste, testide, allkirjastamise ja poeesituse automatiseerimine CI/CD kaudu, beetalevituse testijatele ja pilve seadmefarmiga, mis katab mudeleid, mida teie kasutajad tegelikult kannavad, on see, mis muudab väljalasked kangelastegudest rutiiniks. Otsustage, kes omab torustikku ja allkirjastamisvõtmeid ning kuidas poe ülevaatusaeg on iga väljalaske plaani ehitatud. Tooge oma viimase väljalaske lugu ja lugege kokku käsitsi sammud. Igaüks neist on koht, kus stressirohke väljalase võib tähtaja all valesti minna.

4. **Kas oleme valinud natiivse, platvormideülese või progressiivse veebirakenduse selle toote kogu elu, mitte ainult käivituspäeva jaoks?** Ehitusviis on mobiilirakenduse kulu ja võimekuse suurim hoob aastateks ning kiireks tarnimiseks tehtud valik võib teid lõksu püüda: natiivne ostab rikkaliku seadmejuurdepääsu ja platvormitunde hinnaga, milleks on kaks koodibaasi ja kaks oskuste komplekti, samal ajal kui platvormideülene ja PWA jagavad koodi, kuid lisavad raamistikusõltuvuse või kaotavad ligipääsu mõnele seadme funktsioonile. Suure meeskonna jaoks juhib see otsus värbamist, hoolduseelarvet ja seda, kui kiiresti saate omaks võtta iga-aastase OS-i väljalaske, seega väärib see selgesõnalist omanikku, mitte vaikeväärtust, mille seadis see, kes kirjutas esimese prototüübi. Tooge nõutavad seadmefunktsioonid, jõudlusprofiil, hoolduse horisont ja oskused, mida saate tegelikult värvata, ning olge aus selles, milliseid platvormi funktsioone te iga variandi puhul loobuksite. Ettevõtte ja riigi keskkondades kaaluge, kas rakendus on pikaealine kohustus, mis peab üle elama personalivoolavuse ja aastakümne platvormimuutused, ning salvestage otsus ja selle põhjendus, et tulevane meeskond ei peaks aimama, miks koodibaas välja näeb nii, nagu näeb.

5. **Millist seadme ja OS-i versiooni toetusvahemikku meie päris kasutajad vajavad ja kas testime riistvaral, mida nad tegelikult kannavad, mitte telefonidel meie laudadel?** Killustatus on mobiili normaaltingimus: kasutajad katavad laia valiku ekraanisuurusi, seadme võimsust ja OS-i versioone ning meeskonna lipulaevadel häälestatud rakendus tarnitakse loiult või katkisena tagasihoidlikul riistvaral, mida suur osa teie publikust omab. Toetusvahemiku seadmine on kompromiss ulatuse ja vaeva vahel, sest iga vanem mudel ja OS-i versioon, mida toetada lubate, laiendab testimaatriksit ja hoolduskoormust, seega peab vahemik tulema päris kasutusandmetest, mitte eeldusest. Tooge oma seadme ja OS-i versiooni jaotus, mudelid, mida pilve seadmefarm või labor praegu katab, ning jõudlus, mida olete madala klassi riistvaral mõõtnud, mitte ainult simulaatoritel. Valitsuse kodanikurakenduste jaoks on see peaaegu vaieldamatu, sest te peate teenindama kõiki, sealhulgas vanu seadmeid ja aeglasi ühendusi kasutavaid inimesi ligipääsetavuse kohustuste all, ning ettevõtte parkide puhul peaksite testima täpseid vastupidavaid käsiterminale, mida töötajad kannavad, mitte üldist valimit.

6. **Millised tundlikud andmed seadmes elavad ja kas iga tükk on kaitstud kaotatud, varastatud või kellegi teise käes oleva telefoni vastu?** Mobiilseade rändab taskus ja läheb kaotsi või varastatakse, nii et iga lihtsas failis salvestatud andmed või saladus on ühe kaotatud telefoni kaugusel paljastumisest ning kahjustusulatus kasvab iga kasutajaga. Kaalutlused tõmbavad vastassuundadesse: andmete vahemällu salvestamine seadmes on see, mis teeb võrguühenduseta-esmalt töötama ja hoiab rakenduse kiirena, ometi on iga vahemällu salvestatud üksus kohustus, mis peab asuma platvormi turvalises hoidlas (iOS Keychain või Android Keystore), olema minimeeritud ja ideaalis olema värav biomeetria või pääsukoodi taga. Tooge inventuur sellest, mida rakendus täpselt kohapeal säilitab, kus iga üksus on salvestatud, mis seda avab ja kas kõrge väärtusega ühendused kasutavad sertifikaadi kinnitamist töötava pööramisplaaniga. Ettevõtte keskkondades siduge see mobiilseadmete halduse poliitika ja kaugkustutamisega ning riigi keskkondades käsitlege seadmesisest isikuandmeid privaatsuse ja õigusliku kokkupuutena, mida tuleb põhjendada, dokumenteerida ja auditi all kaitsta.

## Sektori vaade

**Idufirma.** Pisikese meeskonna ja vähese kasvuruumiga ei saa te harva endale lubada kahte natiivset koodibaasi ega kahte oskuste komplekti, seega võidab tavaliselt platvormideülene raamistik või isegi PWA, mis jõuab mõlemasse poodi ühest koodibaasist. Tarnige esmalt võrguühenduseta ühe põhiülesande jaoks, mis loeb, hoidke mis tahes tokenit turvalises hoidlas, mitte lihtsas failis, ja ehitage poe ülevaatusaeg igasse väljalaskesse, et tagasilükkamine ei lõhuks käivituskuupäeva. Jätke vahele sunnitud värskendused, sertifikaadi kinnitamine ja seadmefarm, kuni päris kasutus neid õigustab.

**Väikeettevõte.** Ilma pühendatud mobiilispetsialisti ja kitsa eelarvega kaldute tugevalt ostmise poole ehitamise asemel: koodivaba rakenduse ehitaja, teie müügipunkti või broneerimistarnija white-label rakendus või hästi tehtud PWA teie olemasolevalt veebisaidilt edestab sageli eritellimusrakendust, mida te hooldada ei suuda. Kui tellite rakenduse, omage allkirjastamisvõtmeid ja poekontosid ise, et töövõtja ei saaks teie kohalolekut pantvangi võtta, ning nõudke lepingus ligipääsetavust ja turvalist seadmesisest salvestust. Hoidke ulatus ühe või kahe ülesande juures, mida kliendid telefonis tegelikult teevad.

**Suurettevõte.** Mastaabis on rakendus pikaealine kohustus üle paljude meeskondade, seega standardiseerige ehitusviis, turvalise hoidla muster, CI/CD torustik ja API versioonimise poliitika, mitte laske igal tootel neid taasleiutada. Sisemised töötajaskonna rakendused voolavad tavaliselt läbi mobiilseadmete halduse installimiseks, konfigureerimiseks, kaugkustutamiseks ja poliitikaks, samal ajal kui klienditaotlused vajavad päris kasutust katvat seadmefarmi ning auditeeritud ligipääsetavust ja turvet. Valitsege allkirjastamisvõtmeid, poemandaate ja väljalaske ajastust tsentraalselt, et katkestav taustamuudatus ei jätaks vanemate klientide pikka saba hätta.

**Riigisektor.** Hankereeglid, läbipaistvus ja avalik vastutus kujundavad iga valiku. Peate teenindama kõiki, sealhulgas vanu seadmeid ja aeglasi ühendusi kasutavaid inimesi, seega on ligipääsetavus õiguslik mandaat, mida verifitseeritakse päris abivahenditega, ja lai seadmete toetusvahemik on peaaegu vaieldamatu. Eelistage lähenemisi ja lepinguid, mis väldivad tarnijalukustust, hoiavad andmed teisaldatavana ja lasevad avalikkusel kontrollida, mida rakendus nende andmetega teeb, ning käsitlege seadmesisest isikuandmeid kokkupuutena, mida peate auditi all põhjendama ja dokumenteerima.

## Näited

**Idufirma.** Kolme inimesega idufirma, mis ehitas harjumuste jälgimise rakendust, pidi jõudma nii iOS-i kui ka Androidini, kuid ei saanud endale lubada kahte natiivset koodibaasi ega kahte oskuste komplekti. Nad valisid platvormideülese raamistiku, et üks väike meeskond saaks tarnida mõlemasse poodi, ja kavandasid algusest peale esmalt võrguühenduseta, et kasutaja saaks metroos ilma signaalita harjumuse logida ja hiljem sünkroonida. Nad hoidsid sisselogimistokenit platvormi turvalises hoidlas, mitte lihtsas failis, ehitasid poe ülevaatusaja igasse väljalaskeplaani ja testisid oma seadmete kõrval paaril odaval vanemal telefonil, mis tabas loiu jõudluse, mille nad muidu oleksid tarninud.

**Suurettevõte.** Logistikaettevõte ehitas sisemise rakenduse oma autojuhtidele ja laotöötajatele. Kuna laod ja tarneteed on ebakindla signaaliga, valis meeskond esmalt võrguühenduseta kavandi: skaneerimised ja olekuvärskendused salvestatakse kohapeal ja sünkroonitakse, kui ühendus naaseb. Nad kasutasid platvormideülest raamistikku, et teenindada ühte koodibaasi mõlemale platvormile väikese meeskonnaga. Rakendust levitatakse mobiilseadmete halduse, mitte avalike poodide kaudu, nii et IT kontrollib installimist, konfigureerimist ja turvapoliitikat ettevõtte seadmetel. Tundlikud mandaadid elavad platvormi turvalises hoidlas ja biomeetria avab rakenduse. Pilve seadmefarm testib vastupidavate käsiterminalide representatiivset levikut, mida töötajad tegelikult kannavad.

**Riigisektor.** Riiklik amet tarnis kodanikele suunatud identiteedi ja toetuste rakenduse. Ligipääsetavus oli kõva nõue esimesest päevast: täielik ekraanilugeja tugi, dünaamiline teksti suurus ja tugev kontrast, testitud päris abivahenditega seaduse täitmiseks. Kuna kodanikud kasutavad tohutut valikut seadmeid, toetas meeskond laia valikut vanemaid mudeleid ja aeglaseid ühendusi ning hoidis põhiülesanded võrguühenduseta töötavatena. Tundlikud andmed jäävad seadme turvalisse hoidlasse, biomeetria kaitseb juurdepääsu ja kõrge väärtusega ühendused kasutavad sertifikaadi kinnitamist planeeritud pööramisprotsessiga. API versioonimine hoiab vanemad installitud rakendused töötamas ja turbeparanduste jaoks on olemas haruharva kasutatav sunnitud värskenduse tee. Poe ülevaatusajad on igasse väljalaskeplaani ehitatud.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Mobiil on koht, kus paljud kasutajad teie teenusega kohtuvad, nii et rakendus mõjutab kasutuselevõttu, rahulolu ja ülesannete lõpetamist, mis teie organisatsiooni jaoks loevad. Kiire usaldusväärne hästi kavandatud rakendus suurendab kasutust ja vähendab tugikoormust. Ettevõtete jaoks võib sisemine mobiilirakendus teha liikuva töötajaskonna mõõdetavalt tootlikumaks ja vähendada paberitööd. Valitsuste jaoks laiendab kasutatav kodanikurakendus juurdepääsu ja vähendab kõnekeskuse ja kohapealset nõudlust.

Omamise kogukulu (TCO) osas on lähenemise valik suurim hoob. Natiivne tähendab kahe koodibaasi ja kahe oskuste komplekti eest maksmist rakenduse kogu elu jooksul. Platvormideülene vahetab osa sellest sõltuvuse vastu, mida peate ajakohasena hoidma. Lisaks koodile eelarvestage poetasud ja ülevaatustsüklid, seadmetestimise labor või pilvefarm, pidev OS-i versioonide tugi, kui platvormid väljalaskeid igal aastal teevad, ning turbetöö, mida mobiil nõuab. Alainvesteerimise kulu ilmneb kokkuvarisemistena toetamata seadmetel, turvaintsidentidena kaitsmata seadmesisestest andmetest, tagasi lükatud või viibinud väljalasetena ja kasutajatena, kes loobuvad aeglasest või kohmakast rakendusest.

Juhtumi esitamiseks juhtkonnale siduge rakendus konkreetsete tulemustega: ülesande lõpetamine, säilitamine, töötajaskonna tootlikkus või vähenenud toekulu. Hinnake kogu lähenemisotsust rakenduse elu üle, mitte ainult esimene väljalase, ja nimetage riskid (turve, ligipääsetavuse seadus, poe tagasilükkamine), mida tõsine mobiilipraktika vähendab.

## Antimustrid ja lõksud

- **Mobiili käsitlemine kahandatud veebisaidina**: puute, žestide ja platvormikonventsioonide eiramine.
- **Täiusliku võrgu eeldamine**: võrguühenduseta käsitlust pole, nii et rakendus läheb katki hetkel, kui signaal langeb.
- **Ainult uusimal lipulaeval testimine**: päris kasutajate kantud seadmete kehva jõudluse peitmine.
- **Saladuste salvestamine lihtsates failides**: tundlikud andmed paljastatud, kui seade kaotatakse või varastatakse.
- **Teavituste ülekoormus**: liiga palju tõukeid, nii et kasutajad vaigistavad või kustutavad rakenduse.
- **Poe ülevaatusaja eiramine**: väljalaskeplaanid, mis eeldavad kohest avaldamist ja siis libisevad.
- **Sunnitud värskenduse tee puudumine**: ebaturvalised vanad versioonid elavad edasi ilma viisita neid pensionile saata.
- **Aku ja andmete tühjendamine**: pidev taustatöö ja lobisev võrgusuhtlus, mida kasutajad märkavad.
- **Ligipääsetavus järelmõttena**: kasutajate välistamine ja riigis seaduse rikkumine.
- **Üks koodibaas, mis on sunnitud kõikjal identselt välja nägema**: rakendus, mis tundub mõlemal platvormil võõras.

## Küpsusmudel

**Tase 1: algatamine.** Mobiil on ad hoc ja reaktiivne. Rakendus on ehitatud nagu veebileht, testitud meeskonna enda telefonidel ja läheb sageli võrguühenduseta katki. Turvalisele hoidlale, ligipääsetavusele või poe ülevaatusaegadele mõeldakse vähe. Väljalasked on stressirohke käsitsi kiirustamine ning keegi ei oma ehitusviisi ega allkirjastamisvõtmeid.

**Tase 2: arendamine.** Põhipraktikad ilmuvad, kuid on tootete ja meeskondade vahel ebajärjekindlad. Antud rakenduse jaoks on valitud ehitusviis, see järgib platvormi põhitõdesid ja on testitud mõnel päris seadmel ning olemas on mõningane võrguühenduseta käsitlus ja turvaline hoidla. Ehitused on osaliselt automatiseeritud ja keegi omab poeesitusi, kuid teise meeskonna rakendus võib seda kõike veel teisiti teha või üldse mitte.

**Tase 3: standardimine.** Hea praktika on dokumenteeritud ja jõustatud kogu organisatsioonis. Esmalt võrguühenduseta on vaikeväärtus, dokumenteeritud seadmete toetusvahemikku testitakse seadmelaboris või pilvefarmis ning platvormi disainijuhiseid ja ligipääsetavust järgitakse ja verifitseeritakse päris abivahenditega. Turvaline hoidla, biomeetria ja API versioonimine on standard, CI/CD automatiseerib ehitusi, teste, allkirjastamist ja beetalevitust ning poe ülevaatusaeg on igasse väljalaskesse planeeritud.

**Tase 4: juhtimine.** Mobiili kvaliteeti mõõdetakse ja kontrollitakse lähtetasemete vastu. Kokkuvarisemisi, külmkäivituse ja ekraani renderduse jõudlust, aku ja andmete kasutust ning ülesande lõpetamise määrasid jäädvustatakse pidevalt päris seadmetest ja jälgitakse sihtide vastu mudeli ja OS-i versiooni lõikes, nii et regressioon madala klassi riistvaral tabatakse, mitte ei tarnita. Ligipääsetavust ja turvet auditeeritakse, mitte ei eeldata, teavitustest loobumise ja värskenduste kasutuselevõtu määrasid seiratakse ning toetusvahemikku ja ehitusviisi vaadatakse üle selle tõendi põhjal. Otsused väljalaske parandada või peatada põhinevad mõõdikutel, mitte sellel, kuidas rakendus juhi telefonil tundus.

**Tase 5: orkestreerimine.** Mobiili parandatakse pidevalt ja see on lõimitud üle organisatsiooni ning kohandub, kui seadmemaastik nihkub. Sertifikaadi pööramine, sunnitud värskenduse teed ja tagasipööramine on rutiinsed, toetusvahemik ja ehitusviis piiritletakse ümber tõendite põhjal, kui platvormid iga-aastaseid väljalaskeid teevad, ning kogu kasutajate ja seadmete valik on esmajärgu kodanik. Mobiiliplaneerimine on ühendatud turbe, ligipääsetavuse, API ja tarnepraktikaga, nii et OS-i muutus, uus seadmeklass või poliitikanihe neelatakse rutiinse tööna, mitte hädaolukorrana.

## Arutelumõtted

- Kuidas otsustada natiivse, platvormideülese ja progressiivse veebirakenduse vahel antud toote jaoks?
- Milline seadme ja OS-i versiooni toetusvahemik sobib teie päris kasutajaandmetega ja kuidas seda ajakohasena hoida?
- Kus on esmalt võrguühenduseta teie rakenduses hädavajalik ja kuidas käsitlete sünkroonimiskonflikte?
- Millal on sunnitud värskendus õigustatud ja kuidas vältida kasutajate ebaõiglast blokeerimist?
- Kuidas testida päris seadmetel mastaabis, mis peegeldab teie kasutajaid?
- Millised tundlikud andmed seadmes elavad ja kuidas on iga tükk kaitstud?
- Kuidas austada iga platvormi konventsioone jagatud koodibaasist?

## Põhijäreldused

- Valige ehitusviis (natiivne, platvormideülene või PWA) rakenduse kogu elu jaoks.
- Järgige platvormi disainijuhiseid, et rakendus tunduks tuttav ja vähendaks kasutaja vaeva.
- Kavandage mobiilsete piirangute jaoks: esmalt võrguühenduseta, kokkuhoidlik aku ja andmed, killustatus, väikesed ekraanid.
- Te ei kontrolli väljalaske ajastust; planeerige poe ülevaatus, versioonimine ja sunnitud värskendused.
- Kasutage tõuketeavitusi ja süvalinke vaoshoituse ja nõusolekuga.
- Turvake seadmesisesed andmed turvalise hoidla, biomeetria ja, kus õigustatud, sertifikaadi kinnitamisega.
- Testige päris seadmetel ja automatiseerige mobiilne torustik CI/CD kaudu.
- Tehke ligipääsetavus nõudeks, mis riigi jaoks on õiguslik mandaat.

## Viited ja lisalugemine

- Apple, *Human Interface Guidelines*
- Google, *Material Design* guidelines
- Apple, *App Store Review Guidelines*
- Google, *Google Play developer policies and Android developer documentation*
- OWASP, *Mobile Application Security Verification Standard (MASVS)* ja *Mobile Security Testing Guide*
- React Native projekti dokumentatsioon
- Flutter projekti dokumentatsioon
- Google, *web.dev* juhised progressiivsete veebirakenduste kohta
- U.S. Section 508 ja WCAG (Web Content Accessibility Guidelines) viited mobiilse ligipääsetavuse kohta
- NIST, *Guidelines on mobile device security and management*
