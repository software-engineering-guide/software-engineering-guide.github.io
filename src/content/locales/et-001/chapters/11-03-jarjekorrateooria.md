# 11.3 Järjekorrateooria

## Ülevaade ja motivatsioon

[Järjekorrateooria](https://en.wikipedia.org/wiki/Queueing_theory) on ooteridade matemaatiline uuring. Tarkvarainseneerias on see vaikne teooria tohutu hulga praktika taga. Klienditeeninduse reageerimiskiirus, [kanbani](https://en.wikipedia.org/wiki/Kanban_%28development%29) planeerimine (tõmbepõhine meetod, mis piirab [pooleli olevat tööd](https://en.wikipedia.org/wiki/Work_in_process), et voogu parandada), protsessidevahelised sõnumijärjekorrad, pideva juurutamise torustikud: need kõik on järjekorrad ja need kõik järgivad samu seadusi. Nende seaduste mõistmine laseb meeskonnal arutleda [läbimisaegade](https://en.wikipedia.org/wiki/Lead_time), [läbilaskevõime](https://en.wikipedia.org/wiki/Throughput), võimekuse ja süsteemide piiri lähedal käitamise tegeliku kulu üle, selle asemel et tootmises nende üle üllatuda. See peatükk asub Voo osas, sest järjekorrateooria on voo formaalne alus: see selgitab, *miks* töö ootab ja mis ootamist tegelikult vähendab.

Siin on motivatsioon: intuitsioon järjekordade kohta on usaldusväärselt vale ja vale kallitel viisidel. Inimesed eeldavad, et 90% kasutusmääraga töötav server on „10% kaugusel hädast“, kui tegelikult ooteajad plahvatavad mittelineaarselt, kui kasutusmäär läheneb 100%-le. Nad eeldavad, et pooleli oleva töö (WIP) lisamine kiirendab tarnet, kui see pikendab läbimisaegu. Nad planeerivad võimekust keskmiste ümber, siis varieeruvus hävitab neid. Natuke järjekorrateooriat asendab need kallid intuitsioonid väikese arvu tugevate seostega, kõige olulisem **[Little'i seadus](https://en.wikipedia.org/wiki/Little%27s_law)**, mis kehtivad võrdselt klientide järjekordades, ülesannete tahvlitel ja CI/CD torustikes.

Suurte meeskondade, ettevõtte ja valitsuse jaoks on järjekorrateooria jagatud keel võimekuse ja voo jaoks, mis ühendab rolle, kes muidu räägivad üksteisest mööda. Tootejuhid hoolivad läbimisajast ideest kliendini. SRE-d hoolivad serveri kasutusmäärast ja latentsusest. DevOps meeskonnad hoolivad juurutuse sagedusest. Tugijuhid hoolivad reageerimisaegadest. Need kõik on järjekorramõõdikud ja nende väljendamine ühes raamistikus (saabumismäär, teenindusmäär, kasutusmäär, ooteaeg) laseb organisatsioonil planeerida võimekust, seada realistlikke SLO-sid (teenusetaseme eesmärgid) ja õigustada investeeringuid matemaatikaga, mitte anekdootidega.

## Põhiprintsiibid

- **Kõik, millel on ooteaeg, on järjekord:** sealhulgas piletid, ülesanded, sõnumid ja juurutused.
- **Little'i seadus on ankur:** süsteemis olevad punktid = saabumismäär × süsteemis veedetud aeg (κ = λτ).
- **Kasutusmäär ja ooteaeg on mittelineaarsed:** viimane 15% võimekusest on kõige kallim.
- **Varieeruvus on voo vaenlane:** keskmised peidavad valu; hajuvus loob järjekordi.
- **Pooleli oleva töö vähendamine vähendab läbimisaega:** eesmärk on voog, mitte hõivatus.
- **Mõõtke kogu voogu:** saabumised, teenindus, õnnestumised, ebaõnnestumised, vahelejätmised ja ooteajad.
- **Protsess on järjekordade järjekord:** modelleerige etapid, seejärel optimeerige piiravat.

## Soovitused

### Õppige põhimärgistus selgeks ja kasutage seda järjepidevalt

Käputäis suurusi kirjeldab iga järjekorda. Nende standardimine (kreeka tähed on tavapärased) eemaldab meeskondade vahelise mitmetähenduslikkuse:

- **λ (lambda), saabumismäär:** kui kiiresti uued punktid sisenevad.
- **μ (mu), teenindusmäär:** kui kiiresti punkte käsitletakse. Kuna „teenindusmäära“ kasutatakse mitmetähenduslikult, tasub sageli läbilaskevõime selgesõnaliselt jagada **koguhulgaks (χ)**, **õnnestumismääraks (α)**, **ebaõnnestumismääraks (β)** ja **vahelejätmismääraks (σ)**, kus χ = α + β + σ.
- **ρ (rho), kasutusmäär / liiklusintensiivsus = λ / μ:** kõige olulisem kokkuvõtlik suurus. ρ < 1 tähendab, et järjekord tühjeneb; ρ ≥ 1 tähendab, et see kasvab piiramatult.
- **Ajad:** läbimisaeg (τ, algusest lõpuni), tööaeg (φ, tegelik töötlemine), ooteaeg (ω, ootel) ja sammuaeg (θ, lõpetamiste vahel).
- **ε (epsilon), veasuhe:** ebaõnnestumised ÷ kokku.

Ebaõnnestumiste ja *vahelejätmiste* selgesõnaline nimetamine loeb tarkvaras: punkt, mis hüljatakse (klient, kes loobub, hüljatud ostukorv, tagasi lükatud tööpilet), lahkub järjekorrast teenindamata ja teeskleda, et see „teenindati“, rikub teie mõõdikuid. Jälgige **balking'ut** (otsus mitte liituda), **reneging'ut** (loobumine pärast ootamist) ja **jockeying'ut** (järjekorra vahetamine) esmajärgu tulemustena.

### Ankurdage planeerimine Little'i seadusele

Little'i seadus väidab, et ühtlase süsteemi punktide pikaajaline keskmine arv võrdub keskmise saabumismääraga korrutatud keskmise ajaga, mille iga punkt süsteemis veedab: **κ = λ τ** (klassikaliselt L = λW). See on hämmastavalt üldine (see ei vaja oletust saabumisjaotuse ega teenindusjärjekorra kohta), mis teeb sellest voo planeerimise tööhobuse. Ümber paigutatuna ütleb see, et **läbimisaeg = pooleli olev töö ÷ läbilaskevõime**. See on kanbani ja lean'i matemaatiline alus: kui soovite lühemaid läbimisaegu ja te ei saa läbilaskevõimet tõsta, peate WIP-i vähendama. See annab ka kiireid mõistlikkuse kontrolle. Kui 40 piletit on avatud ja sulgete 8 päevas, võtab keskmine pilet umbes 5 päeva, olenemata sellest, kui hõivatuks keegi end tunneb. Selle ainus nõue on *stabiilsus*: saabumised ei tohi püsivalt ületada lahkumisi (ρ < 1), muidu järjekord ja seaduse eeldused purunevad.

### Austage kasutusmäära mittelineaarsust

Järjekorrateooria kõige olulisem operatiivne õppetund on, et reageerimisaeg tõuseb järsult, mitte järk-järgult, kui kasutusmäär läheneb 100%-le. Bob Wescotti *Seven insights into queueing theory* tabavad praktilisi tagajärgi elavalt:

1. Mida aeglasem teeninduskeskus, seda madalamat tippkasutusmäära peaksite planeerima.
2. Viimast 15%-i millestki on väga raske kasutada.
3. Mida lähemal servale jooksete, seda kõrgem on eksimise hind.
4. Reageerimisaja kasv on piiratud sellega, mitu punkti saab oodata.
5. Need on keskmised, mitte maksimumid: planeerige saba jaoks.
6. Hoiduge inimliku eitamise efektist mitme teeninduskeskuse vahel.
7. Näidake väikeseid parendusi nende parimas valguses.

Kavandamise järeldus: **varuge tahtlikult liikumisruumi.** 70–80% kasutusmäära sihtimine latentsustundlike süsteemide jaoks ei ole raiskamine; see on ennustatava reageerimisaja ostmine. See informeerib otse võimekuse planeerimist ja SLO-sid (peatükid 3.5 ja 9.1).

### Modelleerige protsessid järjekordade järjekorrana

Päris töö voolab läbi etappide ja mitmeastmeline protsess on lihtsalt järjekord, mille punktid on ise igal sammul järjekorras. Modelleerige seda nii: protsessi saabumismäär on etapi 1 saabumismäär; protsessi õnnestumismäär on viimase etapi õnnestumismäär; protsessi vigade ja vahelejätmiste arv on summad üle etappide. Kaks levinud kuju kordub:

- **Lehtrid**, kus punktide arv väheneb iga etapiga (värbamine: kontakt → intervjuu → pakkumine; ostmine: sirvimine → ostukorv → makse; tarne: integreerimine → UAT → tootmine). Optimeerige etappi, mis loeb kõige rohkem: maksimeerige lehtri ülaosa saabumisi, minimeerige lehtri keskel vahelejätmisi (ostukorvi hülgamine) või minimeerige viimase etapi vigu (halvad tootmise väljaviimised).
- **Topeltteemandi** avastus- ja tarnevood (avasta → määratle → arenda → tarni), mida selle raamatu Voo osa käsitleb otse (peatükk 11.1).

**Piirava etapi** (kitsaskoha) leidmine ja leevendamine on see, kus voo parendus tasub; mittepiiravate optimeerimine lihtsalt liigutab järjekorda.

### Siduge järjekorramõõdikud KPI-dega, mida meeskonnad juba kasutavad

Järjekorrasuurused kaardistuvad puhtalt tarne- ja usaldusväärsusmõõdikutele mujal selles raamatus, mis teeb teooria praktiliseks, mitte akadeemiliseks:

- **Tarne läbimisaeg (Dτ)**, „kontseptsioonist kliendini“, on läbimisaja (τ) mõõt ja DORA ([DevOps Research and Assessment](https://en.wikipedia.org/wiki/DevOps_Research_and_Assessment)) mõõdik (peatükk 11.2).
- **Juurutuse sagedus (Dμ)** on teenindusmäära mõõt.
- **Muudatuste ebaõnnestumise määr (Dε)** on veasuhe.
- **Taastamisaeg (Rτ)** on taastamise läbimisaeg, st MTTR (peatükk 9.3).

Eristage mitut **MTTR-i** (keskmine aeg *reageerida*, *parandada*, *taastuda* ja *lahendada*), sest need mõõdavad intsidendijärjekorra erinevaid lõike ja neid aetakse rutiinselt segi. SLI-de/SLO-de/SLA-de (peatükk 9.1) rajamine järjekorra terminitele hoiab sihid ausana ja võrreldavana.

## Kompromissid: plussid ja miinused

| Otsus | Plussid | Miinused |
|---|---|---|
| **Käitage süsteeme kõrge kasutusmääraga** | Madalam riistvara-/kulu ühiku kohta | Mittelineaarsed latentsuse plahvatused; haprad tippude suhtes |
| **Varuge külluslikult liikumisruumi** | Ennustatav latentsus; vastupidav hajuvusele | Kõrgem püsiseisundi kulu; näib „alakasutatuna“ |
| **Piirake WIP-i (kanban)** | Lühemad läbimisaegad; vähem kontekstivahetust | Tundub aeglasem; nõuab distsipliini piiri hoidmiseks |
| **Formaalne järjekorra modelleerimine** | Kvantifitseeritud võimekusotsused; vähem üllatusi | Õppimiskõver; mudelid lihtsustavad segast tegelikkust |
| **Ainult nipid** | Kiire, matemaatikat pole | Vale just seal, kus see on kõige kallim (võimekuse lähedal) |

Korduv kompromiss on **tõhusus versus ennustatavus**: kasutusmäära tõstmine säästab raha, kuni äkki enam ei säästa, mil latentsuse, rikete ja tulekustutamise kulud varjutavad kokkuhoiu. Järjekorrateooria panus on öelda teile, *kus* see kalju on, nii et kompromiss on valik, mitte õnnetus.

## Küsimused meeskonnaga arutamiseks

1. **Milline on teie selgesõnaline kasutusmäära siht iga latentsustundliku süsteemi jaoks ja kes selle heaks kiitis?** Liikumisruum on ennustatava latentsuse tahtlik ostmine, seega peaks see olema väljendatud poliitika, mitte juhus selle järgi, milline koormus juhtus saabuma. Kuna reageerimisaeg tõuseb mittelineaarselt, võib 85% juures töötamine juba tähendada tõusnud sabalatentsust, ometi näeb rahandus liikumisruumi raiskamisena ja surub kasutusmäära üles. Tooge numbrid: praegune kasutusmäär, mõõdetud latentsuskõver ja teie viimase latentsusintsidendi kulu, seejärel näidake, kus kalju igal teenusel asub. Hooajaliste tippudega ettevõtte ja valitsuse süsteemide jaoks (deklareerimishooaeg, registreerumisaknad) seadke siht tipu, mitte keskmise järgi kaljult eemale. Kui keegi ei oma kasutusmäära sihti, ilmuvad latentsusintsidendid ikka „eikuskilt“.

2. **Kus teie süsteemides on järjekord piiramatu, ilma tagasisurveta koormuse maha raputamiseks, kui üle koormatud?** Piiramatu järjekord ei ebaõnnestu graatsiliselt; see laguneb kokkuvarisemiseks, sest saabumised, mis püsivalt ületavad lahkumisi (rho >= 1), tähendavad, et järjekord kasvab piiramatult. Inventeerige oma sõnumijärjekorrad, lõimede kogumid ja päringupuhvrid ning küsige, mis igaühega juhtub, kui saabumismäär ületab teenindusmäära: kas see raputab koormuse maha, rakendab tagasisurvet või kukub kokku? See loeb teravalt ettevõtte skaalal, kus üks küllastunud allavoolu süsteem võib teenuste vahel kaskaadina levida. Tooge koormustesti tulemus või varasem intsident, kus järjekord kuhjus, ja kontrollige, kas süsteem lükkas liigse töö tagasi või püüdis kõike hoida. Lahendus on piiratud järjekorrad selgesõnalise tagasisurve ja Little'i seadusest tuletatud ajalõppudega, nii et ülekoormus raputab maha, mitte ei kaota ümber.

3. **Kas modelleerite oma ideest tootmiseni voogu järjekordade järjekorrana ja kas teie parendused on suunatud päris piirangule?** Mitmeastmeline protsess on järjekord, mille punktid on igal etapil järjekorras, ja mis tahes muu kui piirava etapi optimeerimine lihtsalt liigutab järjekorda. Kaardistage oma tarnelehter (integreerimine UAT-ni tootmiseni või avasta-määratle-arenda-tarni) ja mõõtke igal etapil saabumis-, teenindus-, ooteaja- ja vahelejätmismäärasid, et leida, kus töö tegelikult kuhjub. Meeskonnad optimeerivad rutiinselt etappi, mida nad kõige paremini mõistavad, mitte kitsaskohta, mis kulutab pingutust ja ei liiguta midagi. Tooge etapipõhised ooteaja andmed, mitte sisetunne, sest kitsaskoht on sageli ootusolek (ülevaatus, kinnitus, keskkonna kättesaadavus), mitte tööolek. Kui teate piirangut, sihtige sinna ja jätke mittepiiravad rahule.

4. **Kas kasutate Little'i seadust WIP piirangute seadmiseks või lisate võimekust, et ravida läbimisaegu, mida parandaks ainult rohkem distsipliini?** Little'i seadus ütleb, et läbimisaeg võrdub pooleli oleva tööga jagatuna läbilaskevõimega, seega kui te läbilaskevõimet tõsta ei saa, on ainus alles jäänud hoob lühemate läbimisaegade jaoks WIP vähendamine, mis ei maksa midagi peale vaoshoituse. Konkureeriv tõmme on päris: pooleli oleva töö piiramine tundub aeglasem ja jõudeolev ning surve all olevad juhid pigem palkavad või ostavad riistvara kui ütlevad meeskondadele, et alustage vähem ja lõpetage rohkem. Tooge kõvad numbrid, praegused avatud punktid ja lõpetamismäär etapi kohta, ja arvutage implitseeritud keskmine läbimisaeg, seejärel võrrelge seda sellega, mida inimesed usuvad; vahe on tavaliselt suur ja piinlik. Suures ettevõttes või asutuses tuleks läbimisaja parandusena õigustatud palkamis- või hankenõuet esmalt selle aritmeetika vastu testida, sest töötajate arvu suurendus, mis tõstab WIP-i, võib pikendada just neid läbimisaegu, mida see pidi lühendama.

5. **Kas planeerite võimekust keskmiste ümber või olete kvantifitseerinud varieeruvuse, mis teie järjekordi tegelikult loob?** Järjekorrad tekivad hajuvusest, mitte keskmisest, seega võivad kaks süsteemi identse keskmise koormusega käituda täiesti erinevalt, kui ühel on purskavad saabumised või pika sabaga teenindusajad. Pinge on, et keskmisi on lihtne koguda ja rahustav raporteerida, samal ajal kui hajuvus ja saba on raskemini mõõdetavad ja staatuseuuenduses ebameeldivad. Tooge jaotus, mitte keskmine: saabumiste purskelisus, 95. ja 99. protsentiili teenindus- ja ooteajad ning partiide suurused, mis koondavad töö tippudeks. Ennustatavate tõusudega ettevõtte ja valitsuse süsteemide jaoks (deklareerimishooaeg, palgakäitused, registreerumisaknad, kvartalilõpu koormused) planeerige puhver ja kasutusmäära siht tipuperioodi hajuvuse järgi, sest aastakeskmisele mõõdetud disain ebaõnnestub täpselt siis, kui avalikkus vaatab.

6. **Millised teie järjekorrad loevad vaikselt loobumisi ja tagasilükkamisi, justkui töö oleks teenindatud, ja millist rahuldamata nõudlust see peidab?** Punkt, mis balk'ib, renege'ib või lükatakse tagasi, lahkub järjekorrast käsitlemata ja selle salvestamine „teenindatuna“ rikub korraga teie läbilaskevõime, veasuhte ja võimekuse plaani. Konkureeriv kaalutlus on, et „vastatud kõned“ või „suletud piletid“ näevad töölaual paremad välja kui „helistajad, kes loobusid“, seega on aus number see, mida keegi pole valmis esile tooma. Tooge vahelejätmismäär (σ), balking'u ja reneging'u arvud ning erinevus pakutud koormuse ja teenindatud koormuse vahel, et tegelik nõudlus muutuks nähtavaks. See loeb teravalt valitsuse teenuste osutamises, kus kodanikud, kes loobuvad telefonijärjekorrast või toetustaotlusest, on rahuldamata kohustused, mitte lahendatud juhtumid, ja nende käsitletuna raporteerimine nii moonutab tulemuslikkust kui alahindab võimekust, mida avalikkusel on õigus saada.

## Sektori vaade

**Idufirma.** Teil pole aega formaalseks järjekorra modelleerimiseks ega selle vajadust. Pöörduge kõigepealt kahe odavaima võidu poole: rakendage Little'i seadust oma mahajäämusele, et näha päris läbimisaega, mida teie WIP tähendab, ja jälgige oma kanbani tahvlit etapi osas, kus töö kuhjub, enne kui palkate kitsaskoha vastu, mida ei pruugi olla. Hoidke kasutusmäär kaljult eemal igal latentsustundlikul teel, jättes liikumisruumi, mitte seda häälestades, sest katkestus kasvutipu ajal maksab palju rohkem kui natuke jõudeolevat võimekust.

**Väikeettevõte.** Ilma järjekorraspetsialistita personalis ostke mõõdikud, mitte ehitage mudeleid. Valige tugitöölaud, sõnumivahendaja või majutusplatvorm, mis juba raporteerib saabumismäära, ooteaega ja loobumist, ja lugege neid numbreid, mitte tuletage neid. Raamistage otsus kahe sümptomi jälgimisena: ooteajad, mis tõusevad mittelineaarselt, kui muutute hõivatumaks, ja kliendid, kes loobuvad enne teenindamist, kuna kaotatud klient on järjekorra kulu, mis väikeettevõtet kõige rohkem kahjustab.

**Suurettevõte.** Töö on järjekorramõtlemise muutmine jagatud distsipliiniks paljude meeskondade vahel: üks kokkulepitud märgistus (λ, μ, ρ, läbimisaeg), järjepidevad WIP ja kasutusmäära liikumisruumi poliitikad ning tagasisurve standardid, et küllastunud allavoolu süsteem ei saaks teenuste vahel kaskaadina levida. Seadke SLO-d ja võimekus järjekorra analüüsist, mitte äraarvamisest, ja hallake oma järjekordi portfellina lähtetasemete ja ülevaatustega, nii et ükski üksik meeskond ei jookse isoleeritult kuumalt. Põimige analüüs võimekuse valitsemisse ja auditisse, nii et liikumisruumi siht on dokumenteeritud otsus, mida keegi omab.

**Riigisektor.** Hange, läbipaistvus ja avalik vastutus kujundavad iga võimekusvalikut. Mõõtke kontaktkeskusi ja kodanikele suunatud süsteeme tipuperioodi hajuvuse (deklareerimishooaeg, registreerumisaknad), mitte aastakeskmise järgi ning mehitage, et hoida kasutusmäär kaljult eemal, kui nõudlus tõuseb. Jälgige balking'ut ja reneging'ut rahuldamata avaliku nõudlusena, mitte peitke seda „vastatud kõnede“ sisse, ning õigustage võimekuse kulutusi Little'i seaduse ooteaja hinnangutega, mis annavad audiitoritele ja valitud ametnikele kaitstava, matemaatikaga toetatud juhtumi anekdoodi asemel.

## Näited

**Idufirma.** Viie inimese SaaS-meeskond, kes upub tugimahajäämusesse, eeldab, et peab palkama veel ühe agendi. Enne raha kulutamist rakendavad nad Little'i seadust: 60 avatud piletit ja 12 suletud päevas tähendab, et keskmine pilet ootab umbes 5 päeva, mis ühtib vihaste e-kirjadega. Kanbani tahvlit jälgides märkavad nad, et piletid kuhjuvad inseneeria, mitte toe ootel, seega piiravad nad pooleli olevat tööd ja suunavad veaaruanded otse sprinti, selle asemel et lasta neil järjekorras oodata. Läbimisaeg langeb alla kahe päeva ilma uue palkamiseta ja nad kasutavad vabanenud eelarvet tegeliku kitsaskoha peal.

**Suurettevõte.** Maksete platvorm, mis mõõdab oma autoriseerimisteenust, mõõdab λ ≈ 850 päringut/sekundis ja sõlme kohta μ ≈ 200/sekundis. Naiivselt on see ~5 sõlme (ρ = 0,85), kuid teades, et ρ = 0,85 tähendab juba järsult tõusnud sabalatentsust, varub meeskond ρ ≈ 0,65 peale ja kasutab Little'i seadust lennus olevate päringute arvu ennustamiseks ning järjekorra sügavuste ja ajalõppude seadmiseks. Hooaja tippintsidendid, mis varem ilmusid „eikuskilt“, kaovad, sest meeskond ei tegutsenud enam kõvera järsul osal.

**Riigisektor.** Maksuameti kontaktkeskus modelleerib deklareerimishooaja tuge järjekorrana: saabumistipud (λ), agendi võimekus (μ) ja, kriitiliselt, nende kodanike **vahelejätmismäär (σ)**, kes loobuvad pärast pikki ootamisi. Balking'ut ja reneging'ut jälgides, mitte ainult „vastatud kõnesid“, näeb juhtkond tegelikku rahuldamata nõudlust, mehitab, et hoida kasutusmäär tippude ajal kaljult eemal, ja õigustab lisavõimekust Little'i seaduse ooteaja hinnangutega, mis on kaitstav, matemaatikaga toetatud juhtum avalike kulutuste jaoks, mitte anekdootlik.

## Ärikaalutlused: motivatsioon, ROI ja TCO

Järjekorrateooria tasub end ära, ennetades kahte kallist viga: **ülevarustamine** (jõudeoleva võimekuse eest maksmine, mida te ei vajanud) ja, palju kahjulikumalt, **alavarustamine kaljuservas** (kus väikesed koormuse tõusud põhjustavad suurt latentsust, rikutud SLA-sid, loobunud kliente ja hädakulutust). Kuna 100% kasutusmäära lähedal käitamise kulu on mittelineaarne, on „lisa lihtsalt veidi koormust“ kokkuhoid väike ja miinus katastroofiline, täpselt see asümmeetria, mille natuke matemaatikat muudab tahtlikuks otsuseks. Tulu mõõdetakse vältitud katkestustes, täidetud SLA-des, säilinud klientides, kes muidu balk'iksid, ja rahulikumates valverotatsioonides.

**Omamise kogukulu** osas on raamistik odav kasutusele võtta (see on teadmine, mitte tööriist) ja see parandab peaaegu iga võimekuse-, latentsuse- ja voo otsust, mida suur organisatsioon süsteemi eluea jooksul teeb. Little'i seadus ja WIP piirangud vähendavad läbimisaegu midagi ostmata (puhas protsessivõit), samal ajal kui kasutusmäära distsipliin vahetab tagasihoidliku, ennustatava püsiseisundi kulu kalli, ennustamatu rikke kõrvaldamise vastu. Juhtumi esitamiseks juhtkonnale tõlkige hiljutine latentsusintsident kasutusmäära kõveraks ja näidake, kuidas liikumisruumi siht oleks selle ennetanud, ning kasutage Little'i seadust WIP vähendamise otseseks sidumiseks kiirema tarnega.

## Antimustrid ja lõksud

- **Võimekuse planeerimine keskmiste ümber:** hajuvuse ignoreerimine, mis tegelikult järjekordi loob.
- **Kuumalt jooksmine:** 90%+ kasutusmäära sihtimine latentsustundlikel süsteemidel ja sabalatentsusest šokeeritud olemine.
- **Vahelejätmiste lugemine teenindusena:** loobunud klientide või tagasi lükatud piletite käsitlemine käsitletuna, mõõdikute rikkumine.
- **WIP kuhjamine:** hõivatuse segiajamine läbilaskevõimega ja läbimisaegade pikendamine.
- **Mittekitsaskoha optimeerimine:** etappide parendamine, mis ei ole piirang, ja järjekorra mujale liigutamine.
- **MTTR-ide segiajamine:** „taastumise“ raporteerimine, mõõtes „parandust“, või vastupidi.
- **Piiramatud järjekorrad:** tagasisurvet pole, nii et üle koormatud süsteem laguneb kokkuvarisemiseks, selle asemel et koormust maha raputada.
- **Keskmised kui maksimumid:** disainimine keskmisele ja sabast teate saamine.

## Küpsusmudel

- **Tase 1, algatamine:** Järjekorrad (piletid, ülesanded, sõnumid, juurutused) on haldamata ja reaktiivsed; võimekus on äraarvatud; kasutusmäär jookseb seal, kuhu koormus maandub; latentsusprobleemid üllatavad meeskonda ja neid kustutatakse tulekahjuna tagantjärele.
- **Tase 2, arendamine:** Mõned meeskonnad koguvad põhimõõdikuid (läbilaskevõime, keskmine ooteaeg), kuid loevad neid keskmistena ja rakendavad ebajärjekindlalt; mõned rühmad piiravad WIP-i või jätavad liikumisruumi, samal ajal kui teised jooksevad kuumalt; jagatud märgistust pole, seega praktikad ei liigu meeskondade vahel.
- **Tase 3, standardimine:** Ühine märgistus (λ, μ, ρ, läbimisaeg) on dokumenteeritud ja jõustatud organisatsiooni ulatuses; WIP piirangud ja kasutusmäära liikumisruumi sihid on seatud tahtlikult iga latentsustundliku süsteemi jaoks; mitu MTTR-i on eristatud; piiratud järjekorrad tagasisurvega on teenuste vaikeväärtus.
- **Tase 4, juhtimine:** Järjekordi mõõdetakse ja kontrollitakse lähtetasemete vastu: saabumismäära, teenindusmäära, kasutusmäära, sabalatentsust (p95/p99) ja läbimisaega jälgitakse määratletud sihtide ja SLO-de vastu; järjekorra sügavused, ajalõpud ja liikumisruum on tuletatud Little'i seadusest, mitte äraarvatud; balking'ut, reneging'ut ja vahelejätmismäära loetakse, nii et pakutud koormus on eristatud teenindatud koormusest; võimekusotsuseid vaadatakse üle sellel tõendil, mitte tundel.
- **Tase 5, orkestreerimine:** Voogu modelleeritakse pidevalt järjekordade järjekorrana; kitsaskohad tuvastatakse ja leevendatakse jooksva praktikana; võimekus, SLO-d ja tagasisurve kohanduvad nihkuva nõudluse ja hajuvusega; järjekorramõõdikud seotakse otse DORA ja äri KPI-dega ning organisatsioon tasakaalustab võimekust üle kogu voo ümber, kui koormuse ja riski pilt muutub.

## Arutelumõtted

1. Millise kasutusmääraga teie latentsustundlikud süsteemid tegelikult töötavad ja kus on nende kalju?
2. Rakendage Little'i seadust oma praegusele mahajäämusele: millist läbimisaega teie WIP ÷ läbilaskevõime tähendab ja kas see vastab tegelikkusele?
3. Millised teie järjekordadest loevad vaikselt „vahelejätmisi“ (loobumised, tagasilükkamised), justkui oleksid need teenindatud?
4. Kus lühendaks WIP vähendamine läbimisaega odavamalt kui võimekuse lisamine?
5. Milline etapp teie ideest tootmiseni voos on tõeline kitsaskoht ja kas teie parendused on sinna suunatud?
6. Kas teie töölauad näitavad keskmisi seal, kus tegelikult kahjustab saba?

## Põhijäreldused

- Kliendijärjekorrad, kanbani tahvlid, sõnumijärjekorrad ja juurutustorustikud on kõik järjekorrad, mida valitsevad samad seadused.
- **Little'i seadus (κ = λτ)** ankurdab voo planeerimist: läbimisaeg = WIP ÷ läbilaskevõime.
- Kasutusmäär ja ooteaeg on **mittelineaarsed**: varuge liikumisruumi; viimane 15% on kõige kallim.
- Jälgige kogu pilti: saabumised, teenindus, õnnestumised, **ebaõnnestumised ja vahelejätmised** ning ooteajad; ärge laske loobumisel peituda.
- Modelleerige protsessid **järjekordade järjekorrana** ja parandage **kitsaskohta**, mitte askeldamist.
- Järjekorramõõdikud kaardistuvad otse **DORA/voo** ja **SLI/SLO** mõõtmistele (peatükid 11.1, 11.2, 9.1), andes kogu organisatsioonile ühe keele võimekuse ja voo jaoks.

## Viited ja lisalugemine

- Bob Wescott, *Seven Insights into Queueing Theory* (ja *The Every Computer Performance Book*).
- John D. C. Little, "A Proof for the Queuing Formula L = λW" (1961): Little'i seadus.
- Nicole Forsgren, Jez Humble, Gene Kim, *Accelerate*: voopõhised DORA mõõdikud, mis ühtivad järjekorra KPI-dega.
- Donald Reinertsen, *The Principles of Product Development Flow*: järjekorrad, partii suurus ja WIP majandus.
- Daniel Vacanti, *Actionable Agile Metrics for Predictability*: Little'i seadus rakendatud kanbanile.
- Joel Parker Henderson, *Queueing Theory*: märgistus, KPI-d ja järjekordade järjekord (github.com/joelparkerhenderson/queueing-theory).
- Dan Slimmon, "The most important thing to understand about queues" (2016).
- Wikipedia: "Queueing theory," "M/M/1 queue," "Little's law," "Markov chain."
