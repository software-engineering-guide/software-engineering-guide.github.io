# 12.3 Mallid

Need mallid on kopeeri-ja-kleebi valmis lähtepunktid. Tõstke mis tahes mall oma wikisse, hoidlasse või piletisüsteemi ja täitke nurksulgudes kohahoidjad. Kaldkirjas märkused ja ridasisesed kommentaarid selgitavad, mis igasse jaotisse kuulub; kustutage need, kui jaotis on täidetud. Hoidke mallid kerged: mall, mida on kiirem vahele jätta kui täita, jääb kasutamata. Kohandage pealkirju ja jaotisi oma organisatsioonile, kuid säilitage iga osa mõte.

Mõned allpool kasutatud konventsioonid:

- Tekst `[nurksulgudes]` on kohahoidja, mis tuleb asendada.
- Tekst _kaldkirjas_ või `<!-- kommentaarides -->` on juhis, mis tuleb kustutada.
- Hoidke valmis dokument nii lühikesena, kui see saab olla, vastates samas oma küsimustele.

## Arhitektuuriotsuse kirje (ADR)

```markdown
# ADR [NNNN]: [Otsuse lühike pealkiri]

- Staatus: [Kavandatud | Vastu võetud | Aegunud | Asendatud ADR-iga XXXX]
- Kuupäev: [AAAA-KK-PP]
- Otsustajad: [nimed või rollid]
- Konsulteeritud: [nimed või rollid]

## Kontekst

<!-- Milline probleem, jõud või piirang seda otsust ajendab?
     Esitage faktid ja nõuded neutraalselt. Lisage ainult see, mida
     tulevane lugeja vajab, et mõista, miks otsus oli vajalik. -->

## Otsus

<!-- Esitage valik ühe või kahe selge lausega: "Me hakkame ..." -->

## Kaalutud alternatiivid

<!-- Loetlege realistlikud variandid, mida kaalusite, ja miks iga
     valiti või jäeti valimata. Siin peaks olema vähemalt kaks alternatiivi. -->

- Variant A: [kokkuvõte]; tagasi lükatud, sest [põhjus].
- Variant B: [kokkuvõte]; tagasi lükatud, sest [põhjus].
- Valitud variant: [kokkuvõte]; valitud, sest [põhjus].

## Tagajärjed

<!-- Otsuse ausad tulemused, nii head kui halvad. -->

- Positiivsed: [saadud kasu]
- Negatiivsed: [aktsepteeritud kulud, riskid või piirangud]
- Järgnev: [migratsioonid, uus töö või otsused, mille see käivitab]

## Seotud

<!-- Lingid varasematele ADR-idele, RFC-dele, piletitele või dokumentidele, millega see seondub. -->
```

## RFC / disainidokument

```markdown
# RFC: [Pealkiri]

- Autor(id): [nimed]
- Staatus: [Mustand | Ülevaatuses | Heaks kiidetud | Tagasi lükatud | Teostatud]
- Ülevaatajad: [nimed või rollid]
- Loodud: [AAAA-KK-PP]
- Viimati uuendatud: [AAAA-KK-PP]
- Pilet / jälgimine: [link]

## Kokkuvõte

<!-- Üks lõik: mida see pakub ja miks see loeb. Lugeja peaks
     olemusest aru saama ainuüksi sellest jaotisest. -->

## Probleem ja motivatsioon

<!-- Millist probleemi me lahendame? Keda see mõjutab? Mis juhtub,
     kui me ei tee midagi? Lisage asjakohane taust ja piirangud. -->

## Eesmärgid ja mitte-eesmärgid

- Eesmärgid: [milline näeb välja edu, võimalusel mõõdetav]
- Mitte-eesmärgid: [selgesõnaliselt skoobist väljas, skoobi hiilimise vältimiseks]

## Kavandatud disain

<!-- Dokumendi tuum. Kirjeldage lähenemist, arhitektuuri, andmemudelit,
     liideseid ja põhivoogusid. Kasutage diagramme, kus need selgitavad.
     Selgitage, kuidas see töötab, mitte ainult mis see on. -->

## Kaalutud alternatiivid

<!-- Muud lähenemised ja miks neid ei valitud. Näitab lugejale, et
     disainiruumi on uuritud. -->

## Mõju ja riskid

- Turvalisus ja privaatsus: [tagajärjed ja leevendused]
- Jõudlus ja skaala: [oodatud koormus ja käitumine]
- Käitatavus: [jälgimine, rikkerežiimid, väljalase, tagasipööramine]
- Kulu: [infrastruktuuri või litsentsimise mõju]
- Tagurpidi ühilduvus: [migratsioon ja aegumine]

## Testimise ja väljalaske plaan

<!-- Kuidas muudatust valideeritakse ja turvaliselt välja lastakse. -->

## Lahtised küsimused

<!-- Lahendamata küsimused, mille kohta soovite ülevaatajate arvamust. -->
```

## Järelanalüüs / intsidendi ülevaatus (süüdistuseta)

```markdown
# Järelanalüüs: [Intsidendi pealkiri]

- Intsidendi ID: [ID]
- Intsidendi kuupäev: [AAAA-KK-PP]
- Autorid: [nimed]
- Staatus: [Mustand | Lõplik]
- Tõsidus: [SEV1 | SEV2 | SEV3]

> See ülevaatus on süüdistuseta. Me keskendume süsteemidele ja
> kaasaaitavatele teguritele, mitte üksikisikutele. Eesmärk on õppida
> ja vältida kordumist.

## Kokkuvõte

<!-- Kaks või kolm lauset: mis juhtus, mõju ja lahendus, loetav
     mitte-eksperdile. -->

## Mõju

- Kestus: [algusaeg kuni taastamisajani, ajavööndiga]
- Mõjutatud kasutajad: [ulatus ja arv]
- Ärimõju: [tulu, SLA, maine või muu]

## Ajajoon

<!-- Ajatempliga, faktiline sündmuste jada. Lisage tuvastamine,
     eskaleerimine, põhitoimingud ja taastamine. -->

- [HH:MM] [sündmus]
- [HH:MM] [sündmus]

## Kaasaaitavad tegurid

<!-- Tingimuste ahel, mis intsidendini viis. Eelistage
     „kaasaaitavaid tegureid“ ühele algpõhjusele. -->

## Tuvastamine ja reageerimine

- Kuidas see tuvastati? [häire, kliendiaruanne jne]
- Mis aitas reageerimist?
- Mis reageerimist aeglustas?

## Mis läks hästi

<!-- Tunnustage tõhusaid toiminguid ja kaitsemehhanisme, mis töötasid. -->

## Tegevuspunktid

<!-- Konkreetsed, omanikega ja tähtaegadega. Käsitlege ennetamist,
     tuvastamist ja leevendamist. Jälgige neid tavalises mahajäämuses. -->

| Tegevus | Omanik | Tähtaeg | Tüüp (ennetada/tuvastada/leevendada) | Pilet |
|--------|-------|----------|--------------------------------|--------|
| [tegevus] | [nimi] | [kuupäev] | [tüüp] | [link] |

## Õppetunnid

<!-- Mida peaks laiem organisatsioon kaasa võtma. -->
```

## Ohumudel (STRIDE-põhine)

```markdown
# Ohumudel: [Süsteemi või funktsiooni nimi]

- Autor(id): [nimed]
- Kuupäev: [AAAA-KK-PP]
- Ülevaatajad: [turvakontakt, omanikud]
- Skoop: [mis on ja mis ei ole kaetud]

## Süsteemi ülevaade

<!-- Lühikirjeldus süsteemist, selle eesmärgist ja kasutajatest. -->

## Varad

<!-- Mis väärib kaitsmist: andmed, mandaadid, funktsionaalsus,
     maine. Märkige iga tundlikkus. -->

## Usalduspiirid ja andmevoog

<!-- Kirjeldage või diagrammige komponendid, andmehoidlad, välised
     olemid ja piirid, kus usaldus muutub. -->

## Ohud (STRIDE)

<!-- Iga elemendi puhul kaaluge STRIDE kategooriaid. Salvestage iga
     usutav oht, selle risk ja leevendus või aktsepteeritud risk. -->

| Oht | STRIDE kategooria | Mõjutatud element | Risk (M/K/S) | Leevendus | Staatus |
|--------|-----------------|------------------|--------------|------------|--------|
| [oht] | Võltsimine (Spoofing) | [element] | [risk] | [kontroll] | [avatud/leevendatud/aktsepteeritud] |
| [oht] | Rikkumine (Tampering) | [element] | [risk] | [kontroll] | [staatus] |
| [oht] | Eitamine (Repudiation) | [element] | [risk] | [kontroll] | [staatus] |
| [oht] | Teabe avalikustamine (Information disclosure) | [element] | [risk] | [kontroll] | [staatus] |
| [oht] | Teenusetõrge (Denial of service) | [element] | [risk] | [kontroll] | [staatus] |
| [oht] | Õiguste tõstmine (Elevation of privilege) | [element] | [risk] | [kontroll] | [staatus] |

## Eeldused ja sõltuvused

<!-- Turvaeeldused, millele tuginetakse, ja usaldatavad välised kontrollid. -->

## Lahtised küsimused ja järeltegevused

<!-- Ohud, mis vajavad edasist tööd, jälgitavad piletitena. -->
```

## Käsiraamat

```markdown
# Käsiraamat: [Ülesande või stsenaariumi nimi]

- Teenus: [teenuse nimi]
- Omanik: [meeskond]
- Viimati üle vaadatud: [AAAA-KK-PP]
- Seotud häired: [häirete nimed]

## Eesmärk

<!-- Millal seda käsiraamatut kasutada ja mida see saavutab. -->

## Eeltingimused

<!-- Ligipääs, tööriistad ja õigused, mis on vajalikud enne alustamist. -->

## Tuvastamine / sümptomid

<!-- Mida operaator jälgib: häired, veasignatuurid, töölauad. -->

## Diagnoos

<!-- Samm-sammult kontrollid probleemi kinnitamiseks ja põhjuse
     kitsendamiseks. Lisage täpsed käsud, päringud või töölaua lingid. -->

1. [samm ja oodatud tulemus]
2. [samm ja oodatud tulemus]

## Lahendus

<!-- Konkreetsed, järjestatud sammud parandamiseks või leevendamiseks.
     Märkige iga riskantne või pöördumatu samm ja kuidas edu kontrollida. -->

1. [samm]
2. [taastumise verifitseerimine]

## Tagasipööramine

<!-- Kuidas toiminguid tagasi võtta, kui lahendus teeb asja hullemaks. -->

## Eskaleerimine

<!-- Kellega ühendust võtta ja millal eskaleerida. Teisene valve,
     omav meeskond ja müüja kontaktid. -->

## Viited

<!-- Töölauad, seotud käsiraamatud, arhitektuuridokumendid. -->
```

## Teenuse README / teenusekataloogi kirje

```markdown
# [Teenuse nimi]

- Omav meeskond: [meeskond]
- Valve: [rotatsiooni link]
- Tase / kriitilisus: [Tase 1 | 2 | 3]
- Hoidla: [link]
- Staatus: [Aktiivne | Aegunud]

## Mida see teeb

<!-- Üks lõik teenuse vastutusest ja selle tarbijatest. -->

## Arhitektuur

<!-- Põhikomponendid, sõltuvused (ülesvoolu ja allavoolu) ning link
     disainidokumendile või diagrammile. -->

## Liidesed

- API-d / lõpp-punktid: [link spetsifikatsioonile]
- Avaldatud / tarbitud sündmused: [teemad]
- Andmehoidlad: [andmebaasid, vahemälud, ämbrid]

## Käitusaeg ja juurutus

- Keskkonnad: [dev, staging, prod]
- Kuidas juurutada: [torustiku link ja protsess]
- Konfiguratsioon ja funktsioonilipud: [kus ja kuidas]

## Jälgitavus

- Töölauad: [lingid]
- Häired: [lingid]
- Logid: [kust neid leida]
- SLO-d: [link]

## Operatsioonid

- Käsiraamatud: [lingid]
- Levinud ülesanded: [skaleerimine, taaskäivitus, tagantjärele täitmine]
- Teadaolevad probleemid ja piirangud: [märkused]

## Alustamine (uutele panustajatele)

<!-- Kuidas lokaalselt ehitada, testida ja käitada. -->

## Kontaktid

- Slacki / vestluskanal: [link]
- Eskaleerimine: [tee]
```

## SLO / veaeelarve poliitika

```markdown
# SLO ja veaeelarve poliitika: [Teenuse või reisi nimi]

- Omanik: [meeskond]
- Jõustumiskuupäev: [AAAA-KK-PP]
- Ülevaatuse tempo: [nt kvartaalne]

## Teenusetaseme indikaatorid (SLI-d)

<!-- Määratlege iga SLI täpselt: mõõdetav suurus, kuidas seda
     mõõdetakse ja kust (ideaalis kasutaja vaatenurgast). -->

| SLI | Määratlus | Andmeallikas |
|-----|-----------|-------------|
| Käideldavus | [nt õnnestunud päringud / kõik päringud] | [allikas] |
| Latentsus | [nt päringute osakaal alla X ms] | [allikas] |

## Eesmärgid (SLO-d)

| SLI | Siht | Mõõtmisaken |
|-----|--------|--------------------|
| Käideldavus | [nt 99,9%] | [nt veerev 28 päeva] |
| Latentsus | [nt 95% alla 300 ms] | [veerev 28 päeva] |

## Veaeelarve

<!-- Lubatud ebausaldusväärsus: 100% miinus siht, üle akna. Esitage
     eelarve konkreetselt (nt minutit/kuus). -->

- Eelarve: [tuletatud lubatud hulk]

## Poliitika, kui eelarve on ammendatud

<!-- Kokkulepitud tagajärjed. Tehke need konkreetseks ja jõustatavaks. -->

- [nt Külmutage mittekriitilised funktsioonide väljalasked, kuni eelarve taastub.]
- [nt Prioriseerige töökindlustööd järgmises planeerimistsüklis.]
- [nt Eskaleerige inseneeria juhtkonnale, kui rikutakse kaks akent järjest.]

## Poliitika, kui eelarve on terve

<!-- Millist lisariski meeskond võib võtta, nt kiiremad väljalasked. -->

## Häirestamine

<!-- Selle SLO-ga seotud kuluvuskiiruse häired ja lävendid. -->
```

## Riskiregistri kirje

```markdown
## Risk: [Riski lühike pealkiri]

- Riski ID: [ID]
- Tõstatamise kuupäev: [AAAA-KK-PP]
- Omanik: [nimi või roll, kes vastutab selle riski haldamise eest]
- Kategooria: [turvalisus | operatiivne | vastavus | finantsiline | tarne | müüja]
- Staatus: [Avatud | Leevendamisel | Aktsepteeritud | Suletud]

### Kirjeldus

<!-- Esitage risk kujul: põhjus -> sündmus -> tagajärg. Mis võiks
     juhtuda ja miks see loeb. -->

### Hindamine

- Tõenäosus: [Madal | Keskmine | Kõrge]
- Mõju: [Madal | Keskmine | Kõrge]
- Üldhinnang: [tuletatud tõenäosusest x mõjust]

### Praegused kontrollid

<!-- Mis seda riski juba täna vähendab. -->

### Leevendusplaan

<!-- Kavandatud toimingud tõenäosuse või mõju vähendamiseks,
     omanike ja kuupäevadega. Kui risk aktsepteeritakse, märkige, kes
     selle aktsepteeris ja miks. -->

| Tegevus | Omanik | Tähtaeg | Staatus |
|--------|-------|----------|--------|
| [tegevus] | [nimi] | [kuupäev] | [staatus] |

### Ülevaatus

- Järgmine ülevaatuse kuupäev: [AAAA-KK-PP]
- Otsus / märkused: [mis tahes aktsepteerimise kinnitus või muudatus]
```

## Projekti üheleheküljeline / tootekokkuvõte

```markdown
# [Projekti või toote nimi]: üheleheküljeline

- Sponsor: [nimi]
- Juht: [nimi]
- Kuupäev: [AAAA-KK-PP]
- Staatus: [Idee | Heaks kiidetud | Pooleli | Tarnitud]

## Probleem

<!-- Üks lõik: kliendi- või ärprobleem ning tõendid, et see on päris
     ja väärib lahendamist. -->

## Sihtrühm

<!-- Kellel see probleem on ja kes saab selle lahendamisest kasu. -->

## Kavandatud lahendus

<!-- Lühikirjeldus sellest, mida me ehitame või muudame. Hoidke see
     kavatsuse, mitte teostuse üksikasjade tasemel. -->

## Miks nüüd

<!-- Põhjus teha seda praegu, mitte hiljem. -->

## Edumõõdikud

<!-- Kuidas me teame, et see töötas. Eelistage mõõdetavaid tulemusi. -->

- [mõõdik ja siht]

## Skoop

- Skoobis: [mida me teeme]
- Skoobist väljas: [mida me ei tee]

## Riskid ja lahtised küsimused

<!-- Peamised ebakindlused ja sõltuvused. -->

## Ligikaudne plaan ja vahe-eesmärgid

<!-- Kõrgetasemelised etapid ja ligikaudne ajastus. -->

## Kulu ja ressursid

<!-- Vajalikud inimesed, aeg ja eelarve. -->
```

## Valve üleandmise märkmed

```markdown
# Valve üleandmine: [AAAA-KK-PP]

- Lahkuv: [nimi]
- Saabuv: [nimi]
- Teenus(ed): [nimed]

## Üldstaatus

<!-- Üks rida: vaikne, mürarikas või käimasolev probleem. -->

## Avatud intsidendid

<!-- Kõik aktiivsed või hiljuti lahendatud intsidendid, mida järgmine
     reageerija peab teadma, linkidega. -->

- [intsident, staatus ja mis on veel jäänud]

## Käimasolevad või kavandatud muudatused

<!-- Juurutused, migratsioonid, hooldusaknad või eksperimendid, mis
     võivad häireid põhjustada. -->

## Mürarikkad või ebausaldusväärsed häired

<!-- Häired, mis käivitusid, ja nende tegelik tähendus, et järgmist
     inimest ei eksitataks. Märkige kõik ajutised vaigistused ja nende aegumine. -->

## Jälgitavad punktid

<!-- Mõõdikud või süsteemid, mis kalduvad murettekitavas suunas. -->

## Ootel järeltegevused

<!-- Järgmisele vahetusele üle antud ülesanded, piletilinkidega. -->

## Märkused

<!-- Kõik muu kasulik: ligipääsu veidrused, müüja probleemid, kontekst. -->
```

## Muudatustaotlus (reguleeritud muudatuste kontrolli jaoks)

```markdown
# Muudatustaotlus: [Muudatuse pealkiri]

- Muudatuse ID: [ID]
- Taotleja: [nimi]
- Esitamise kuupäev: [AAAA-KK-PP]
- Tüüp: [Standardne | Tavaline | Hädaolukord]
- Prioriteet: [Madal | Keskmine | Kõrge]
- Staatus: [Esitatud | Kinnitatud | Tagasi lükatud | Teostatud | Suletud]

## Muudatuse kirjeldus

<!-- Mis muutub ja miks. Viidake piletile või nõudele. -->

## Mõjutatud süsteemid ja komponendid

<!-- Mõjutatud teenused, andmed, keskkonnad ja kasutajad. -->

## Põhjendus ja ärimõju

<!-- Muudatuse põhjus ja selle tegemata jätmise mõju. -->

## Riskihinnang

- Riskitase: [Madal | Keskmine | Kõrge]
- Võimalik mõju, kui muudatus ebaõnnestub: [kirjeldus]
- Mõju turvalisusele, privaatsusele või vastavusele: [kirjeldus]

## Teostusplaan

<!-- Järjestatud sammud, vastutavad osapooled ja ajastus. -->

## Testimise ja valideerimise plaan

<!-- Kuidas edu enne ja pärast muudatust verifitseeritakse. -->

## Taganemise / tagasipööramise plaan

<!-- Kuidas muudatus tagasi pöörata, kui see ebaõnnestub, ja taastamisaeg. -->

## Ajakava

- Kavandatud aken: [algus ja lõpp, ajavööndiga]
- Oodatud seisakuaeg: [kestus või puudub]

## Kinnitused

| Roll | Nimi | Otsus | Kuupäev |
|------|------|----------|------|
| Muudatuse omanik | [nimi] | [kinnita/lükka tagasi] | [kuupäev] |
| Tehniline ülevaataja | [nimi] | [kinnita/lükka tagasi] | [kuupäev] |
| Muudatuste nõuandekogu | [nimi] | [kinnita/lükka tagasi] | [kuupäev] |

## Teostusjärgne ülevaatus

<!-- Tulemus, ilmnenud probleemid ja kas taganemine oli vajalik. -->
```

## Andmekaitse mõjuhinnangu (DPIA) kontuur

```markdown
# Andmekaitse mõjuhinnang: [Töötlemistegevuse nimi]

- Hindaja: [nimi]
- Kuupäev: [AAAA-KK-PP]
- Ülevaatajad: [andmekaitseametnik / privaatsuskontakt]
- Staatus: [Mustand | Üle vaadatud | Kinnitatud]

## 1. Töötlemise kirjeldus

<!-- Milliseid isikuandmeid töödeldakse, kuidas, kes ja mis eesmärgil.
     Lisage andmevood kogumisest kustutamiseni. -->

- Andmesubjektid: [kellest andmed on]
- Andmekategooriad: [isikuandmete tüübid, märkige erikategooriad]
- Eesmärgid: [miks andmeid töödeldakse]
- Vastuvõtjad ja töötlejad: [kes andmeid saab või käsitleb]
- Säilitusperiood: [kui kaua andmeid hoitakse ja kustutamismeetod]
- Rahvusvahelised edastused: [sihtkohad ja edastusmehhanism]

## 2. Vajalikkus ja proportsionaalsus

<!-- Kas töötlemine on eesmärgi jaoks vajalik? Kas see on kõige vähem
     tüütu võimalus? Mis on õiguslik alus või volitus? -->

- Õiguslik alus / volitus: [alus iga eesmärgi jaoks]
- Andmete minimeerimine: [miks iga väli on vajalik]
- Täpsuse ja säilituse põhjendus: [märkused]
- Kuidas andmesubjekti õigusi toetatakse: [juurdepääs, kustutamine jne]

## 3. Konsulteerimine

<!-- Konsulteeritud sidusrühmad ja, kus asjakohane, andmesubjektid. -->

## 4. Riskid isikutele

<!-- Tuvastage privaatsusriskid ja hinnake igaüht. -->

| Risk isikutele | Tõenäosus | Tõsidus | Üldine |
|---------------------|-----------|----------|---------|
| [nt volitamata ligipääs tundlikele andmetele] | [M/K/S] | [M/K/S] | [hinnang] |

## 5. Riski vähendamise meetmed

<!-- Iga riski kohta leevendus ja jääkrisk pärast seda. -->

| Risk | Meede | Jääkrisk | Aktsepteerija |
|------|---------|---------------|-------------|
| [risk] | [kontroll] | [M/K/S] | [nimi] |

## 6. Tulemus ja kinnitus

- Jääkrisk vastuvõetav: [Jah | Ei]
- Meetmed kinnitanud: [nimi, roll]
- Konsulteerimine järelevalveasutusega nõutav: [Jah | Ei]
- Ülevaatuse kuupäev: [AAAA-KK-PP]
```
