# 10.18 Avatud lähtekoodi programmikontor (OSPO) ja ülesvoolu panustamine

## Ülevaade ja motivatsioon

Teie organisatsioon töötab juba [avatud lähtekoodiga tarkvaral](https://en.wikipedia.org/wiki/Open-source_software): operatsioonisüsteemid, keeled, andmebaasid ja teegid, mis teie toodet kannavad, on enamasti kirjutatud inimeste poolt, kes teie heaks ei tööta. Peatükk 10.3 käsitleb hanget ja litsentsivastavust ning peatükk 10.12 avatud-versus-suletud otsust. See peatükk räägib funktsioonist, mis teeb selle kõik koherentseks: [avatud lähtekoodi programmikontor](https://en.wikipedia.org/wiki/Open_Source_Program_Office) (OSPO), meeskond, kes omab seda, kuidas ettevõte avatud lähtekoodi tarbib, sellesse panustab ja seda välja laseb. OSPO on raskuskese suhtele, mis on muidu laiali igal insenerul, kes kirjutab `import`.

Enamik organisatsioone libisevad avatud lähtekoodi ükshaaval sõltuvuse kaupa, seejärel avastavad kogunenud ekspositsiooni korraga: litsentsiküsimus omandamise hoolsuskontrolli ajal, kriitiline teek ühe kurnatud hooldajaga, turbenõuanne koodis, millest keegi ei teadnud, et nad seda tarnivad. OSPO muudab selle rabelemise hallatud võimekuseks. See seab tarbimispoliitika, mis võimaldab, mitte ei blokeeri, otsustab, millal ülesvoolu panustamine ärile teenib, haldab projekte, mille te välja laskete, ja rakendab avatud koostööd ettevõtte sees [InnerSource](https://en.wikipedia.org/wiki/Inner_source) kaudu. See on strateegiline funktsioon, mis on seotud teie tarkvarainseneeria väärtustega (peatükk 1.1), mitte vastavuse linnuke.

Ettevõtete jaoks on ajend skaala: tuhanded sõltuvused, ekspordi- ja litsentsikohustused üle jurisdiktsioonide ning sajad insenerid, kes igaüks teevad iga päev väikeseid avatud lähtekoodi otsuseid. Üks kontor annab sellele laialivalgumisele selgroo. Valitsuse jaoks on ajend poliitika ja avalik usaldus. „Vaikimisi avatud lähtekood“ ja „avalik raha, avalik kood“ on üha enam seadus, seega vajavad avalikud asutused kedagi, kes oskab koodi ohutult avaldada, taaskasutada üle asutuste ja panna tarnijad vastutama avatud standardite eest. Mõlemas keskkonnas tasub OSPO end ära, muutes nähtamatu, hinnastamata riski tahtlikuks, eelarvestatud tööks.

## Põhiprintsiibid

- **Avatud lähtekood on kahesuunaline suhe, mitte tasuta ladu.** Te tarbite, panustate ja laskete välja ning OSPO omab kõiki kolme.
- **Panustamine on strateegia, mitte heategevus.** Ülesvoolu viimine vähendab privaatpaikade kandmise kulu ja ostab teile mõju.
- **Võimaldage kiiret rada, ärge valvake väravat.** Poliitika, mis on aeglasem kui koodi kopeerimine, ignoreeritakse, seega tehke vastavusrada kiireimaks.
- **Rahastage hooldajaid, kellest sõltute.** Ühisvara ei ole ennast ülal pidav ja teie kõige kriitilisemal teegil võib olla üks tasustamata autor.
- **Hallake seda, mida välja laskete, või ärge laske seda välja.** Hüljatud projekt kahjustab teie mainet rohkem kui iial ükski projekt.
- **Mõõtke kaasatust, et saaksite seda parandada.** Lugege panuseid, sõltuvuste tervist ja heakskiitmise aega, mitte pressiteateid.
- **Valitsuses olge vaikimisi avatud ja avaldage vaikimisi.** Avatus on norm; sulgemine on dokumenteeritud erand.

## Soovitused

### Seadke üles teie tegelikkusele vastava suurusega OSPO

Alustamiseks ei vaja te suurt meeskonda. Idufirmas võib OSPO olla üks insener kirjaliku mandaadi ja mõne tunniga nädalas. Ettevõttes on see väike keskne rühm pluss föderatiivne eestvõitlejate võrgustik, mis on põimitud tootemeeskondadesse. Olenemata suurusest andke sellele selge harta, mis katab neli vastutust: tarbimispoliitika ja vastavus, ülesvoolu panustamine, oma projektide väljalaskmine ja haldamine ning kogukonna- ja rahastussuhted. Paigutage see kohta, kust see näeb nii inseneeriat kui õigust, sageli aruandes CTO-le või inseneeria asepresidendile punktiirjoonega õigusele ja turbele. Rikkerežiim on OSPO, mis elab täielikult õiguse sees ja muutub pidurdajaks; lahendus on mehitada see inseneridega, kes tarnivad, nii et selle juhised kannavad usaldusväärsust meeskondadel, mida see teenindab.

### Tarbige vastutustundlikult ja tehke turvaline rada lihtsaks

Tarbimine on see, kus enamik riske sisse tuleb, seega tehke hea käitumine vaevatuks. Pakkuge kureeritud sisemist kataloogi eelkontrollitud komponentidest, automaatset litsentsi- ja haavatavuseskaneerimist torustikus ning selgeid vaikeväärtusi, mida arendaja saab järgida ilma piletit esitamata. Toetuge peatüki 10.3 litsentsidistsipliinile ning peatüki 2.18 tarneahela ja sõltuvuste tervise praktikatele: kinnitage versioone, genereerige tarkvara komponentide nimekiri, jälgige [tarkvara tarneahelat](https://en.wikipedia.org/wiki/Software_supply_chain) kompromiteeritud või hüljatud pakettide osas ja jälgige elutsükli lõppu, enne kui see sunnib migratsiooni. OSPO töö ei ole iga sõltuvust käsitsi heaks kiita. See on ehitada kaitsepiirded nii, et üheksakümmend viis protsenti valikutest on automaatselt turvalised ja ainult tõeliselt ebatavalised juhtumid jõuavad inimeseni.

### Panustage ülesvoolu, sest see tasub, mitte sellepärast, et see on tore

Käsitlege ülesvoolu panustamist majandusliku otsusena. Iga privaatpaik, mida kannate sõltuvuse vastu, on maks, mida maksate iga uuenduse peal igavesti, kuni muudatus maandub ülesvoolu või hargnemine triivib nii kaugele, et omate seda täielikult. Parenduse tagasi panustamine kustutab selle maksu. Ülesvoolu viimine ostab ka mõju suuna üle, nii et komponendi teekaart, millele toetute, painutub teie vajaduste poole, ja see annab märku pädevusest inseneridele, keda soovite palgata. Andke oma arendajatele kiire, dokumenteeritud rada: eelkinnitatud panustaja litsentsileping või developer certificate of origin, kerge heakskiit, mis kinnitab, et muudatust on ohutu jagada, ja juhtkonna aeg, mis on tööks eelarvestatud. Kui alternatiiv on hooldada püsivat [hargnemist](https://en.wikipedia.org/wiki/Fork_(software_development)) projektist, mida te ei kontrolli, on tagasi panustamine peaaegu alati odavam.

### Laske välja oma projektid päris valitsemisega

Kui teete oma ehitatud tarkvara avatud lähtekoodiks, tehke seda tahtlikult või üldse mitte. Otsustage esmalt, kas kood on jagamist väärt kaup või suletuna hoidmist väärt eristaja, kasutades peatüki 10.12 arutluskäiku. Kui laskete välja, valige litsents, mis vastab teie kavatsusele (lubav kasutuselevõtu maksimeerimiseks, copyleft ökosüsteemi vastastikuna hoidmiseks), dokumenteerige, kes mida otsustab, kirjaliku valitsemismudeli kaudu ja registreerige projekti nimele [kaubamärk](https://en.wikipedia.org/wiki/Trademark), et saaksite seda väärkasutuse eest kaitsta, hoides samal ajal koodi vabana. Kohustuge päris haldamisele: avalik probleemijälgija, panustamisjuhend, käitumiskoodeks ja turbepoliitika koordineeritud avalikustamisega, et teatajad teaksid, kuidas teieni jõuda (peatükk 4.2). Nimetage hooldaja ja eelarvestage tema aeg. Projekt, mille käivitate suure kärata ja aasta pärast hülgate, teeb teie mainele rohkem kahju kui see, mida te iial ei tarninud.

### Rakendage InnerSource'i ettevõttesiseseks koostööks

Harjumused, mis teevad avatud lähtekoodi töötavaks (avalikud hoidlad, selged panustamisjuhendid, teenetepõhine ülevaatus, madal lävi esimeseks paigaks), töötavad sama hästi tulemüüri taga. InnerSource tähendab, et iga insener saab leida, kasutada ja parandada mis tahes sisemist projekti, saates pull-requesti üle meeskonnapiiride, selle asemel et esitada pilet ja oodata. See murrab silosid, levitab koodi taaskasutust ja treenib teie inimesi täpselt selles töövoos, mida nad kasutavad, kui panustavad väliselt. OSPO on InnerSource'i loomulik kodu, sest see omab juba tööriistu ja kultuurilist käsiraamatut. Alustage mõne kõrge väärtusega jagatud teegiga, avaldage nende panustamisjuhendid sisemiselt ja premeerige meeskondi, kes võtavad välispaiku graatsiliselt vastu.

### Rahastage ja säilitage hooldajaid, kellest sõltute

Teie tootmissüsteem võib toetuda teegile, mida hooldab üks inimene oma vabal ajal. See on tarneahela risk ja aus vastus on aidata koormat kanda. Tuvastage oma kõige kriitilisemad sõltuvused oma komponentide nimekirjast, leidke need õhukese hooldajabaasiga ja valige igaühe jaoks vastus: sponsoreerige hooldajat otse, panustage inseneeriaega, liituge sihtasutusega, mis projekti rahastab, või viimase abinõuna valmistuge hargnema või asendama. Ühisvara rahastamine on odavam kui hädaolukord, mis selle kokkuvarisemisele järgneb, ja see hoiab komponendid, millele toetute, tervena ja liikumas suunas, mida saate mõjutada.

### Seadke kiiresti heaks kiitev panustamispoliitika

Panustamispoliitika on olemas selleks, et öelda jah kiiresti, mitte öelda ei aeglaselt. Täpsustage, mida insener tohib panustada ilma küsimata (veaparandused, dokumentatsioon, väikesed funktsioonid projektidele, mida te juba kasutate), mis vajab kerget kontrolli (kõik, mis puudutab eristajat või patenti) ja kuidas intellektuaalomandit ja panustajalepinguid käsitletakse ühe korra, tsentraalselt, mitte panuse kaupa. Automatiseerige igavad osad: litsentsikontrollid, eelallkirjastatud ettevõtte panustajaleping ja bot, mis märgib harvaesineva esitluse, mis vajab inimsilmi. Mõõtke heakskiitmise aega ja käsitlege aeglast järjekorda poliitika veana.

## Kompromissid: plussid ja miinused

| Lähenemine | Plussid | Miinused |
| --- | --- | --- |
| Keskne OSPO | Järjepidev poliitika, sügav ekspertiis, selge omand | Võib muutuda kitsaskohaks, kui see ainult valvab ega võimalda iial |
| Föderatiivne OSPO (eestvõitlejad meeskondades) | Skaleerub, hoiab otsused inseneridele lähedal | Vajab tugevat koordineerimist või poliitika triivib lahku |
| Panustamine ülesvoolu | Kustutab privaatpaikade maksu, ostab mõju, aitab värbamisel | Jooksev pingutus, IP ülevaatus, töö kellegi teise ajakava järgi |
| Privaatsete hargnemiste kandmine | Täielik kontroll, tarne teie ajajoonel | Püsiv hooldusmaks, triivib ülesvoolu turbeparandustest |
| Oma projekti väljalaskmine | Ökosüsteem, maine, jagatud hooldus | Päris haldamise kulu; hülgamine kahjustab mainet |
| Hooldajate rahastamine | Kaitseb kriitilisi sõltuvusi, ostab head tahet | Otsene kulu ja rahastatavate valimine on poliitiline |
| OSPO puudumine (ad hoc) | Seadistuskulu null | Nähtamatu õiguslik, turbe- ja jätkusuutlikkuse võlg |

Keskne pinge on kontrolli ja võimaldamise vahel. OSPO, mis vaatab iga sõltuvuse ja iga panuse käsitsi üle, tundub turvaline, kuid sellest saab asi, mille ümber insenerid marsruuditavad, mis toodab nähtamatuid varjusõltuvusi, mida te üritasite vältida. OSPO, mis avaldab ainult rõõmsaid juhiseid ilma automaatse jõustamiseta, ignoreeritakse hetkel, kui tähtaeg lähenema hakkab. Lahendus on sama, mis jookseb läbi peatüki 10.3: automatiseerige tavajuhtum nii, et vastavusrada on kiireim rada, ja reserveerige inimotsustus tõeliselt uudsele. Saage see tasakaal õigeks ja kontor on jõukordisti; saage see kummaski suunas valesti ja see on kas pidur või dekoratsioon.

## Küsimused meeskonnaga arutamiseks

1. **Kes omab teie suhet avatud lähtekoodiga täna ja kas ta suudaks homme raskele küsimusele vastata?** Kui võimaliku omandaja juristid küsiksid teie litsentsiinventuuri või ajakirjanik küsiks, milline hooldamata teek asub teie maksetee peal, kas vastusega on seotud nimi? Enamiku organisatsioonide jaoks on aus vastus „mitte keegi“, mis tähendab, et iga insener kujundab vaikselt poliitikat ja keegi ei vastuta summa eest. Tooge tõendid koosolekule: proovige toota kinnitatud litsentside nimekiri, tarkvara komponentide nimekiri ja isik, kes käsitleks copyleft-küsimust hoolsuskontrolli ajal. Kui need artefaktid ei ole olemas või osutavad mitte kellelegi, olete leidnud oma esimese OSPO ülesande. Otsus, mida teha, ei ole, kas funktsioon olla, vaid kes seda omab ja millist mandaati ta kannab, isegi kui kontor on üks inimene üheks päevaks nädalas.

2. **Kas kannate privaatpaiku, mida võiksite ülesvoolu viia, ja mis see teile maksab?** Paljud meeskonnad hoiavad vaikset hunnikut kohalikke muudatusi oma sõltuvuste vastu, rakendades neid käsitsi iga uuenduse peal uuesti ja neelates liitmisvalu, nagu oleks see loodusseadus. Iga selline paik on korduv maks ja iga on kandidaat tagasi panustamiseks, et maks kaoks. Tooge üksikasjad: loetlege hargnemised ja kohalikud paigad, mida teie ehitus tegelikult kannab, hinnake iga ühe inseneritunnid aastas ja märkige, millised ülesvoolu projektid muudatuse tõenäoliselt vastu võtaksid. Konkureeriv kaalutlus on päris, sest ülesvoolu viimine võtab pingutust nüüd ja jookseb hooldaja ajakava järgi, kuid võrdlus on selle vastu, et maksta paigamaksu igavesti. Vastus peaks muutma „me lihtsalt rakendame selle alati uuesti“ tahtlikuks valikuks, panustamisrajaga, mis on piisavalt kiire, et insenerid seda kasutaksid.

3. **Milline sõltuvus teeks kõige rohkem haiget, kui selle hooldaja minema kõnniks, ja mida selle vastu teete?** Kuskil teie pinus on komponent, mis peataks tulu- või missioonikriitilise teenuse, kui see katki läheks, mida hooldab inimene või käputäis inimesi, keda te pole iial rahastanud ega tänanud. Ühisvara tundub tasuta täpselt kuni hetkeni, mil see ei ole, ja selle õppetunni kallis versioon on rabelemine pärast hülgamist või paikamata haavatavust. Tooge oma komponentide nimekiri ja järjestage sõltuvused plahvatusraadiuse järgi, seejärel märkige mõne parima hooldajate arv ja rahastuse seis. Iga kriitilise, õhukese mehitusega sõltuvuse jaoks otsustage ette, kas sponsoreerite, panustate aega, liitute sihtasutusega või valmistute asendama. See muudab latentse üksiku rikkepunkti hallatud suhteks, mida peetakse samale standardile kui mis tahes muud operatiivriski (peatükk 2.18).

4. **Enne kui teete järgmise sisemise tööriista avatud lähtekoodiks, kas olete valmis seda aastaid haldama või tarnite käivituse ja lõpuks vabanduse?** Avalik väljalase on püsiv kohustus: probleemijälgija, mida keegi peab triaažima, turbepostkast, mida keegi peab jälgima, ja nimi, mida keegi peab kaitsma. Meeskonnad ulatavad avatud lähtekoodi poole värbamise või hea tahte abistamiseks ja avastavad siis, et hüljatud projekt aegunud probleemidega kahjustab mainet, mida nad lootsid ehitada, rohkem kui midagi tarnimata jätmine oleks teinud. Tooge tõendid: loetlege projektid, mida olete juba välja lasknud, ja näidake igaühe puhul selle avatud probleemide vanust, kas nimetatud hooldajal on eelarvestatud tunnid, kas sellel on valitsemismudel, registreeritud kaubamärk ja koordineeritud avalikustamise poliitika ning kas kood on jagamist väärt kaup või suletuna hoidmist väärt eristaja (peatükk 10.12). Konkureeriv kaalutlus on, et päris haldamine maksab inseneeriaega, mida võiksite tootele kulutada, seega on aus valik sageli laskda välja vähem asju ja hallata neid korralikult. Ettevõtte jaoks tähendab see õiguse- ja brändiülevaatust enne käivitust; valitsuse jaoks tähendab see, et kaubamärk, avalikustamiskanal ja vaikimisi avaldamise erandite protsess on lahendatud enne, kui hoidla avalikuks muutub.

5. **Kui kaua kulub inseneril tegelikult sõltuvuse heakskiitmiseks või panuse kinnitamiseks ja kas see on aeglasem kui teie ümbersõit?** Avatud lähtekoodi poliitika konkureerib otse kiireima lahendusega, mille insener leida suudab, ja iga protsess, mis on aeglasem kui koodi kopeerimine, möödutakse, tootes nähtamatuid varjusõltuvusi, mida kontor pidi vältima. Pinge on kontroll versus võimaldamine: iga käsitsi ülevaatus lisab auditijälje ja tabab harvaesineva tõelise probleemi, kuid lisab ka latentsi, mis lükkab mediaanjuhtumi vastavusrajalt maha. Tooge numbrid koosolekule: standardse sõltuvuse ja standardse panuse mõõdetud heakskiitmise aeg, automaatselt versus inimese poolt käsitletud otsuste osa ja erandite arv, mis eelmisel kvartalil tõeliselt otsustusvõimet vajasid. Ettevõttes, kus sajad insenerid teevad igaüks iga päev väikeseid otsuseid, muutub kahepäevane järjekord vaikselt tuhandeteks möödutud ülevaatusteks; valitsuses põrkub sama latents hanke- ja auditikohustustega, mis nõuavad paberijälge, mille ümbersõit vahele jätab, seega lahendus on tavajuhtumi automatiseerimine, mitte suurema värava mehitamine.

6. **Millised sisemised projektid saaksid InnerSource'ist kõige rohkem kasu ja mis takistab teist meeskonda täna teile pull-requesti saatmast?** Praktikad, mis teevad avatud lähtekoodi töötavaks (avalikud hoidlad, panustamisjuhendid, teenetepõhine ülevaatus, madal lävi esimeseks paigaks), tasuvad tulemüüri taga silode murdmise, taaskasutuse levitamise ja inimeste treenimisega täpselt selles töövoos, mida nad kasutavad väliselt panustamiseks. Konkureeriv kaalutlus on, et sisemise projekti avamine nõuab panustamisjuhendit, vaba ülevaatuse võimekust ja otsust, milline kood peab turbe- või regulatiivsetel põhjustel piiratuks jääma. Tooge üksikasjad: nimetage kõrge väärtusega jagatud teegid, märkige, millised avaldavad juba sisemise panustamisjuhendi, ja kirjeldage, kuidas meeskondadevahelist pull-requesti täna käsitletakse, kas seda tervitatakse või kaob see järjekorda. Ettevõtte jaoks mõõdetakse tulu vältitud dubleeritud sisemiste ehituste kaudu paljude meeskondade üle; valitsuse jaoks laieneb sama harjumus üle asutuste piiride asutustevahelise taaskasutusena, nii et vaikimisi avaldamine ja jagatud komponendid vähendavad dubleeritud avalikke kulutusi, mitte ei korruta neid.

## Sektori vaade

**Idufirma.** Andke kontor ühele nimetatud inseneril mõneks tunniks nädalas ühelehekülgse hartaga, mitte komiteele. Eelistage vaikimisi lubavaid litsentse skanneriga torustikus, viige ülesvoolu ainult need käputäis privaatpaiku, mis tegelikult igal uuendusel haiget teevad, ja seadke üles väike igakuine sponsorlus ühe hooldajaga teegile, ilma milleta te tõesti elada ei saa. Kiirus loeb siin rohkem kui katvus: vastavusrada, mis on kiirem kui koodi kopeerimine, võidab põhjaliku poliitika, mida keegi ei järgi.

**Väikeettevõte.** Te ei mehita pühendatud OSPO-d, seega ostke võimekus, mis on põimitud tööriistadesse, mida te juba käitate: skanner, mis märgib litsentsi- ja haavatavuseprobleemid, ja kureeritud eelkontrollitud komponentide kataloog. Raamistage töö litsentsivastavuse ja sõltuvuste tervise hügieenina, mitte programmina: teadke, mis on teie tarkvara komponentide nimekirjas, teadke, mida iga litsents kohustab, ja teadke, milline ühe hooldajaga sõltuvus teeks haiget, kui see kaoks. Eelistage skaneerimise ja kataloogimise ostmist oma ehitamisele.

**Suurettevõte.** Käitage väikest keskset kontorit pluss föderatiivset eestvõitlejate võrgustikku, mis on põimitud tootemeeskondadesse, nii et poliitika jääb järjepidevaks, samal ajal kui otsused jäävad inseneridele lähedale. Automatiseerige litsentsi-, haavatavuse- ja ekspordiskaneerimine, katke iga insener eelkinnitatud panustajalepinguga ja jälgige heakskiitmise aega raporteeritud mõõdikuna. Rahastage sihtasutusi oma kriitiliste sõltuvuste taga, käitage InnerSource'i üle paljude hoidlate ja hallake kogu vara portfellina tervise- ja kaasatusmõõdikutega, mitte üksikute otsuste laialivalgumisena.

**Riigisektor.** Tegutsege vaikimisi avatud lähtekoodi ja avalik-raha-avalik-kood all: avaldage uued teenused avalikus hoidlas, kui ei kehti dokumenteeritud turbe- või privaatsuserand. Käitage asutustevahelist kataloogi, et meeskonnad taaskasutaksid enne ehitamist, kirjutage avatud lähtekoodi ja avatud standardite nõuded hankesse, et tarnijad tarniksid taaskasutatavat koodi säilitatud õigustega, ja käsitlege koordineeritud avalikustamist avaldatava koodi osas. Rahastage jagatud teekide hooldust, millest mitmed asutused sõltuvad, et ükski üksik meeskond ei omaks vaikselt taristut, millele kogu valitsus toetub.

## Näited

**Idufirma.** Kahekümne inimese idufirma teeb oma juhtiva platvormiinseneri osaajaga OSPO omanikuks ühelehekülgse hartaga. Ta seab lihtsa tarbimispoliitika (lubavad litsentsid eelkinnitatud, copyleft üle vaadatud, skanner torustikus) ja märkab, et meeskond kannab kolme privaatpaika avatud lähtekoodiga järjekorrateegi vastu, mida igal uuendusel valusalt uuesti rakendatakse. Ta viib kõik kolm ülesvoolu; kaks võetakse kuu jooksul vastu, kustutades uuendusmaksu jäädavalt. Ta teeb ühe väikese sisemise tööriista avatud lähtekoodiks päris README, litsentsi ja turbekontaktiga, enamasti inseneride meelitamiseks, ning seab üles igakuise sponsorluse ühe hooldajaga parserile, millest toode sõltub. Mitte miski sellest ei vaja töökohta, ainult nimetatud omanikku ja selget mandaati.

**Suurettevõte.** Globaalne pank käitab kuuest inimesest koosnevat keskset OSPO-d pluss föderatiivset avatud lähtekoodi eestvõitlejate võrgustikku, mis on põimitud igasse tooterühma. Keskne meeskond omab poliitikat, automaatset litsentsi- ja ekspordivastavuse skaneerimist ning panustaja litsentsilepingut, mis katab iga inseneri esimesest päevast. Eestvõitlejad käsitlevad kohalikku ülevaatust ja juhendavad oma meeskondi panustamisel. Pank rahastab mitmeid sihtasutusi, mille projektid on tema kauplemissüsteemide aluseks, panustab parandusi ülesvoolu laialt kasutatavasse andmeraamistikku, et lõpetada hargnemise hooldamine, ja käitab InnerSource'i kahesaja sisemise hoidla üle, nii et iga meeskond saab saata pull-requesti igale teisele. Standardse panuse heakskiitmise aeg on alla kahe päeva, jälgitud mõõdikuna, mida OSPO igal kvartalil raporteerib.

**Riigisektor.** Riiklik digiagentuur tegutseb „vaikimisi avatud lähtekood“ ja avalik-raha-avalik-kood mandaadi all. Selle OSPO avaldab uued teenused avalikus hoidlas, kui ei kehti dokumenteeritud erand turbe või privaatsuse tõttu, käitab valitsusteülest kataloogi, et asutused taaskasutaksid koodi enne selle ehitamist, ja kirjutab avatud lähtekoodi ning avatud standardite nõuded hankesse, nii et tarnijad tarnivad taaskasutatavat, hästi dokumenteeritud koodi valitsuse säilitatud õigustega. Kontor käsitleb ka avaldatava koodi koordineeritud turbeavalikustamist ja rahastab jagatud identiteeditegi hooldust, millest mitmed asutused nüüd sõltuvad, et ükski üksik meeskond ei omaks vaikselt komponenti, millele kogu valitsus toetub.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Selgeim tulu on välditavate, kallite üllatuste kõrvaldamine. Haldamata avatud lähtekood toodab kriise, mis saabuvad oma ajakava järgi: copyleft-rikkumine, mis ilmneb omandamise hoolsuskontrolli ajal, hädamigratsioon surnud komponendilt, rikkumine, mis jälgitakse sõltuvuseni, mida ükski inventuur ei loetlenud. OSPO muudab need väikese tõenäosusega, suure kuluga sündmused püsivaks, eelarvestatud tööks. Lisage kihina korduvad kokkuhoiud ülesvoolu viimisest: iga privaatpaik, mille pensionile saadate, lõpetab iga tulevase uuenduse maksustamise ja suurel varal liitub see päris inseneeriavõimekuseks, mis tagastatakse tootetööle.

[Omamise kogukulu](https://en.wikipedia.org/wiki/Total_cost_of_ownership) pearaamatus on kontor odav selle suhtes, mida see kaitseb. Selle kulu on väike meeskond, mõni skaneerimis- ja kataloogitööriist ning tagasihoidlik hooldajate rahastus. Pange see selle puudumise kulu vastu: õiguslik vastutus, ebaõnnestunud või viibinud hoolsuskontroll, turbeintsidendid, sisemiste ehituste dubleerimine asjadest, mis on juba avatud lähtekoodina olemas, ja hargnemiste aeglane veritsus, mida keegi ei valinud hoida. On ka tulutõusu, mida on raskem hinnastada, kuid mis on päris: mõju komponentide suuna üle, millest sõltute, värbamis- ja mainelisa usaldusväärsest avatud lähtekoodi kohalolekust ning kiirem tarne, sest insenerid taaskasutavad, mitte ehitavad uuesti. Juhtumi esitamisel juhtkonnale raamistage OSPO kui tarneahela haldus enamiku teie koodibaasi jaoks, strateegilise dividendiga peal. Valitsuses lisage vastavuse mõõde, sest avatust sageli mandateeritakse ja selle hästi tegemine väldib nii mittevastavust kui dubleeritud avalikke kulutusi.

## Antimustrid ja lõksud

- **OSPO kui värav.** Kontor, mis ainult vaatab üle ja blokeerib, iial ei võimalda, saab ümbersõidu, tootes varjusõltuvusi, mida see pidi vältima.
- **Panustamisteater.** Avatud lähtekoodi strateegia välja kuulutamine, tehes samal ajal heakskiitmisprotsessi nii aeglaseks, et keegi tegelikult ei panusta.
- **Hüljatud väljalase.** Projekti avaldamine käivitusblogipostitusega, siis ühtki probleemi iial triaažimata, kahjustades mainet rohkem kui vaikimine oleks.
- **Hargne-ja-unusta.** Sõltuvuse hargnemine ühe parenduse jaoks ja seejärel selle igavesti kandmine, triivides ülesvoolu turbepaikadest.
- **Nõrkade hooldajate peal sõitmine.** Kriitilisest ühe hooldajaga teegist sõltumine ja selle taga oleva isiku iial rahastamata, tänamata või aitamata jätmine.
- **Kaubamärgi hooletus.** Projekti väljalaskmine ilma selle nime kaitsmata, seejärel hargnemise või tarnija teie mainel kauplemise vaatamine.
- **Ainult õiguse omand.** OSPO täielik paigutamine õigusesse, nii et selle juhised ei kanna inseneeria usaldusväärsust ja meeskonnad lülitavad selle välja.
- **Edevusmõõdikud.** Tähtede ja pressimainimiste lugemine sõltuvuste tervise, heakskiitmise aja ja pensionile saadetud privaatpaikade asemel.

## Küpsusmudel

- **Tase 1, algatamine:** Insenerid lisavad, paikavad ja aeg-ajalt avaldavad avatud lähtekoodi ilma poliitika ja omanikuta. Tarbimine, panustamine ja väljalaskmine on reaktiivsed ja ad hoc, juhitud individuaalsest initsiatiivist. Privaatsed hargnemised kuhjuvad märkamatult, keegi ei rahasta ühtki ülesvoolu projekti ja keegi ei suudaks hoolsuskontrolli ajal litsentsiküsimusele vastata.
- **Tase 2, arendamine:** Põhipraktikad ilmuvad, kuid varieeruvad meeskonniti. Ligikaudne tarbimispoliitika ja kinnitatud litsentside nimekiri on olemas ning keegi on lõdvalt vastutav, kuid panustamine on aeglane ja juhtumipõhine ning mõned rühmad teevad palju rohkem kui teised. Mõned kriitilised sõltuvused on teada, kuid jätkusuutlikkus, väljalasked ja haldamine jäävad ebajärjekindlaks.
- **Tase 3, standardimine:** Hartaga OSPO omab tarbimist, panustamist, väljalaskmist ja kogukonda ning praktikad on dokumenteeritud ja jõustatud üle organisatsiooni. Skaneerimine ja tarkvara komponentide nimekiri on automatiseeritud, olemas on eelkinnitatud panustajaleping ja kiire heakskiitmise rada, välja lastud projektidel on päris valitsemine, kaubamärgid ja turbepoliitikad ning InnerSource levib. Valitsuse meeskonnad avaldavad vaikimisi.
- **Tase 4, juhtimine:** Avatud lähtekoodi funktsiooni mõõdetakse ja kontrollitakse lähtetasemete vastu. Heakskiitmise aega jälgitakse sihi vastu, panuste mahtu ja ülesvoolu vastuvõtumäära raporteeritakse, sõltuvuste tervise ja hooldajate arvu töölauad märgivad üksikuid rikkepunkte, kõige riskantsemate sõltuvuste rahastatud hooldajate katvust jälgitakse ning privaatpaikade ja hargnemiste inventuur kahaneb kvartal kvartali haaval. Välja lastud projektidel on mõõdetud probleemidele reageerimise ajad, erandeid vaadatakse üle kindlal tempol ja edevusmõõdikud, nagu tähed, jäetakse nende kasuks maha.
- **Tase 5, orkestreerimine:** Avatud lähtekood on hallatud strateegiline võimekus, mis on lõimitud inseneeria, õiguse, turbe ja hanke planeerimisega ning pidevalt kohandatud. Panustamine on rutiinne, kriitilisi hooldajaid ja sihtasutusi rahastatakse, organisatsioon haldab hästi käitatud projekte ja suunab ökosüsteeme, millest ta sõltub, ning InnerSource on norm. Kaasatuse ja tervise mõõdikud toidavad pidevat parendust ning portfelli tasakaalustatakse ümber, kui sõltuvused, riskid ja mandaadid nihkuvad.

## Arutelumõtted

1. Kus on joon OSPO vahel, mis võimaldab, ja selle vahel, mis valvab, ja kuidas te väljastpoolt teaksite, millise olete ehitanud?
2. Milliseid oma privaatpaiku või hargnemisi kannate harjumusest, mitte vajadusest, ja mis oleks vaja kolme parima ülesvoolu viimiseks?
3. Kuidas peaksite otsustama, milliseid hooldajaid ja sihtasutusi rahastada, kui kriitiliste sõltuvuste nimekiri on eelarvest pikem?
4. Mis teie järgmises väljalaskes tegelikult muutuks, kui peaksite selle avaldama päris valitsemise, kaubamärgi ja koordineeritud avalikustamise poliitikaga esimesest päevast?
5. Avaliku sektori lugejatele: milline on kaitstav protsess koodi vaikimisi avaldamisest vabastamiseks, vaikselt printsiipi õõnestamata?
6. Millised sisemised teegid saaksid InnerSource'ist kõige rohkem kasu ja mis takistab teist meeskonda täna teile pull-requesti saatmast?

## Põhijäreldused

- OSPO omab kogu suhet avatud lähtekoodiga: vastutustundlik tarbimine, ülesvoolu panustamine, oma projektide väljalaskmine ja hooldajate säilitamine, kellest sõltute.
- Ülesvoolu panustamine on strateegia, mitte heategevus; see kustutab privaatpaikade korduva maksu, ostab mõju suuna üle ja aitab värvata.
- Tehke vastavusrada kiireimaks automatiseerimise ja kureerimise kaudu, nii et kontor võimaldab insenere, mitte ei valva neid.
- Laske oma projektid välja ainult päris valitsemise, valitud litsentsi, kaitstud kaubamärgi ja koordineeritud turbeavalikustamisega või ärge laske neid üldse välja.
- Rahastage ja aidake kriitilisi hooldajaid, kellele teie tootmissüsteem toetub, sest ühisvara ei ole ennast ülal pidav.
- Rakendage InnerSource'i avatud lähtekoodi koostöö toomiseks ettevõtte sisse ning valitsuses olge vaikimisi avatud, avaldage vaikimisi ja taaskasutage enne ehitamist.

## Viited ja lisalugemine

- Nadia Eghbal, *Working in Public: The Making and Maintenance of Open Source Software*
- Nadia Eghbal, *Roads and Bridges: The Unseen Labour Behind Our Digital Infrastructure*
- Karl Fogel, *Producing Open Source Software: How to Run a Successful Free Software Project*
- Danese Cooper ja Klaas-Jan Stol (toim.), *Adopting InnerSource: Principles and Case Studies*
- The Linux Foundation ja TODO Group, *OSPO guides and Open Source Program Office resources*
- The Linux Foundation ja TODO Group, *State of OSPOs and Open Source Management* (iga-aastane uuringusari)
- Heather Meeker, *Open (Source) for Business*
- Open Source Initiative, *The Open Source Definition* ja heakskiidetud litsentside nimekiri
- Free Software Foundation Europe, *Public Money, Public Code* kampaaniamaterjalid
- U.S. Federal Source Code Policy ja Code.gov juhised
