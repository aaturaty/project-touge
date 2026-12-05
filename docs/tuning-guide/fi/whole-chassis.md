[![Project Touge choriso's Tuning Bible](../banner.png)](README.md)

[In English](../whole-chassis.md)

# Alusta kokonaisuutena

## Lyhyesti

Tämä luku kokoaa aiheluvut yhdeksi työtavaksi. Tässä pelissä isoimmat vivut ovat vakaajajako, jousen pituus, rengaskoko ja diffin kaasulukko: kokemuksemme mukaan jokainen niistä on ollut pitkällä touge-reitillä sekunteja. Vaimentimet, camber, toe ja painopiste ovat viimeistelyä, joiden vaikutus aikaan on usein kohinan alla, mutta ne muuttavat tuntumaa.

Etene isosta pieneen, yksi muutos kerrallaan, ja ratkaise oire sillä vivulla, joka vaikuttaa siihen vaiheeseen eniten. Kun kaksi vaihtoehtoa ovat noin puolen sekunnin sisällä, pidä se, joka tuntuu hallittavammalta.

Merkit: ● vahvistettu pelissä tai pelin koodissa, ◐ Tougen simulaatiomallista tai päätelty, ei testattu pelissä, ○ oikean auton teoria.

Aiheluvut: [Vakaajat](anti-roll-bars.md) · [Jouset](springs.md) · [Renkaat](tyres.md) · [Vaimentimet](dampers.md) · [Camber ja toe](camber-and-toe.md) · [Korin dimensiot](body-dimensions.md) · [Diffi](differential.md)

## Isoimmat vivut

Vivun koko on suurin mitattu ero pitkällä touge-reitillä simulaatiomallissa tai pelikellolla. Luvut tulevat eri autoista ja lähtökohdista, joten ne kertovat suuruusluokan, eivät lupausta.

| Säätö | Vivun koko | Kokemus | Vaikuttaa eniten |
| --- | --- | --- | --- |
| Vakaajajako | Iso | ◐ Jopa noin viisi sekuntia. ● Jaon siirto eteen korjasi pitkän auton jarrutusaliohjauksen ja herkän perän pelissä. | Tasapaino koko mutkan läpi |
| Diffin kaasulukko | Iso alapäässä, sitten tasainen | ◐ 0 selvästi hitain ja avoin diffi paljon hitaampi. Sen yläpuolella tulokset ovat ristiriitaisia (ks. Varmistamatta). ● 0,24–0,30 taka-akselilla on toiminut pelissä. | Ulostulo |
| Jousen pituus | Iso | ● Muutama millimetri lisää etupituutta on ollut pelissä yli kaksi sekuntia nopeampi. | Joustovara, kuopat, kaasu-aliohjaus |
| Rengaskoko | Iso | ◐ 285–325 mm vs 265 mm noin kaksi sekuntia. | Pito ja välityksen pituus |
| Loppuvälitys | Keskikokoinen | ◐ Lyhyet autot hyötyivät 5–10 % pienemmästä loppuvälityksestä lähes kaksi sekuntia. | Kiihtyvyys mutkista |
| Jousen jäykkyys | Keskikokoinen | ◐ Ääripäät olivat 2–4 s hitaampia kuin alueen keskikohta. | Korin liike ja kuopat |
| Jarrujako | Keskikokoinen | ◐ 40 % edessä oli useimmilla autoilla 0,5–0,7 s nopeampi. ● Etupainotteinen jako on tehnyt sisäänmenosta turvallisen pelissä. | Jarrutus ja sisääntulo |
| Vaimentimet | Pieni ajalle, iso tuntumalle | ◐ Lähes neutraaleja simulaatiomallissa. ● Takavaimentimet +20 % tuntui pelissä erittäin hyvältä. | Siirtymien nopeus |
| Raide ja offset | Pieni | ◐ +0,10 m molemmilla akseleilla +1,4 % pitoa; koko reitillä usein kohinaa. | Mutkapito |
| Camber ja toe | Pieni | ◐ Camber ≤ 3,5 % sivupitoa, toe alle sekunnin. | Viimeistely |
| Painopiste, caster, Ackermann | Ei mitattavaa | ◐ Kierros kohinaa. | – |

## Säätöjärjestys

Järjestys etenee isosta pieneen niin, ettei myöhempi säätö kumoa aiempaa. Jos palaat aiempaan vaiheeseen, tarkista sen jälkeiset vaiheet uudelleen.

1. **Renkaat ja kori:** rengaskoko, vanneosa ja offset lokasuojan sisällä. Rengas määrää pidon ja säteen, joten se on kaiken muun pohja.
2. **Välitykset:** vasta renkaan jälkeen, koska vain kokonaisvälitys (vaihde × FD jaettuna renkaan säteellä) ratkaisee ●.
3. **Jousen pituus:** tarpeeksi joustovaraa, ettei jousitus lyö rajoittimeen (perusalusta jättää vähintään 19 mm joustovaraa ◐; pelissä on toiminut etu ×1,07 ja taka ×0,90 oletuksesta ●).
4. **Jouset:** jäykkyys massan mukaan, sitten pituus uudelleen, koska jäykempi jousi nostaa koria ●.
5. **Vakaajat:** jako akselivälin mukaan ja kokonaisjäykkyys kallistuksen mukaan. Tämä on tärkein tasapainosäätö.
6. **Diffi:** ensin kaasulukko, sitten preload ja moottorijarrulukko ulostuloon ja sisääntuloon.
7. **Jarrujako:** kierto ja vakaus sisääntulossa.
8. **Vaimentimet:** slow bump ja slow rebound siirtymien nopeuteen. Fast-arvot vain kuoppiin ja guttereihin.
9. **Camber ja toe:** viimeistely.

Tougen **perusalusta** (Säädä › Säädä › Alusta) antaa lähtöarvot vaiheille 2–8 auton omasta fysiikasta ja dimensioista ◐. Varsinainen hionta alkaa sitten oireista.

**Touge noudattaa tätä järjestystä.** **Perusalusta** (Säädä › Säädä › Alusta, Luonne-perusalustapainike) ratkaisee aloitusalustan ja diffin auton omasta fysiikasta niin, että rajoittimeen jää vähintään 19 mm joustovaraa ja preload pysyy alle 3 %:n vetomomentista ◐; **Luonne ◐** -palkit näyttävät, mitä kukin muutos tekee; ja **oireneuvoja** antaa enintään kolme yhden askeleen muutosta ja kertoo myöhemmin, auttoivatko ne. Välitykset ja Alusta kertovat, millä renkailla, moottorilla, massalla ja etupainolla niiden arvot laskettiin, ja rivi muuttuu keltaiseksi, kun olet sen jälkeen vaihtanut jotain niistä. Paina vaiheen 1 tai moottorin vaihdon jälkeen **Laske uudelleen** ennen kuin hiot vaiheita 2–8. Kun yhdistelmä toimii, tallenna se Setupit-ikkunan **Presetit**-välilehdellä ja rastita vain osat, jotka sen kuuluu sisältää: alustan ja diffin preset siirtyy toiseen setupiin koskematta sen välityksiin.

## Näin testaat

1. **Yksi muutos kerrallaan.** Kun muutat kahta asiaa, et tiedä, kumpi teki eron. Poikkeus on pari, joka kuuluu yhteen, kuten jousi ja sen pituus samaan korkeuteen.
2. **Riittävän iso askel.** Yksi liukuriaskel jakautuu välityksissä, jousissa, vaimentimissa, camberissa, toessa ja diffin lukoissa 20 pykälään ●, joten välityksen voi asettaa 0,4 %:n tarkkuudella. Pelin näyttämä välitys on fysiikan välitys ●. Pieni askel häviää silti kohinaan. Hyödylliset askeleet: vakaaja noin 10 % kokonaisjäykkyydestä tai 2–4 %-yksikköä jakoa, jousen pituus 4 mm, jousi noin 10 %, vaimennin noin 20 %, diffi 0,05, jarrujako 2 %-yksikköä, camber 0,5° ja toe 0,1°.
3. **Sama testipaikka.** Aja sama mutka tai osuus samalla vaihteella. Koko kierros kertoo tuloksen; yksittäinen mutka kertoo, mitä muutos teki.
4. **Tunne kohina.** Kokemuksemme mukaan saman setupin ajot hajoavat noin 0,8 s kuuden minuutin reitillä ●. Alle sekunnin eroa ei voi osoittaa yhdellä ajolla.
5. **Kirjaa tuntuma ajan lisäksi.** Kirjaa, mitä auto teki jarrutuksessa, sisääntulossa, keskikohdassa ja ulostulossa, ei pelkkää aikaa. Tougen Säädä-välilehden Oire-näkymä käyttää samoja neljää vaihetta.
6. **Koko kierros ratkaisee.** Muutos on parempi vain, jos se lyhentää kierrosta tai tekee autosta selvästi hallittavamman. Yhden mittarin, kuten tasaisen ympyrän pidon, parannus voi hidastaa kierrosta: takatoe-in nosti ympyräpitoa 2–4 %, mutta kierros hidastui ◐.

**Ohjaimella ohjausavustin on aina päällä ●.** Ohjausavustimen Off-taso ei anna suoraa ohjausta ohjaimella eikä näppäimistöllä. Peli käyttää silti avustinta tiukimmalla etuluistorajallaan (105 %). Suora ohjaus on vain ratilla. Ohjaimella käytetään Off/Gamepad-profiilia, jossa ei ole näppäimistön lisävakautusta. Simulaatiomallin kokeessa avustin muutti pitoa vain vähän (−1,2 % tiukassa mutkassa, 0 nopeassa) ◐, joten se ei selitä simulaation ja pelin eroja. Tuntumaan se voi silti vaikuttaa, koska se pitää etupyörät lähellä huippupitoa ◐.

## Oireesta säätöön

Tämä hakemisto kokoaa aihelukujen oiretaulukot. Kokeile ensin ensisijaista muutosta ja vasta sitten toissijaista. Aiheluvuissa on lisää yksityiskohtia.

| Vaihe | Oire | Ensisijainen muutos | Toissijainen |
| --- | --- | --- | --- |
| Jarrutus mutkaan | Auto aliohjaa jarrulla ja sitä joutuu kääntämään väkisin | Siirrä vakaajajakoa eteen ● | Jarrujakoa 2 %-yks. taakse |
| Jarrutus mutkaan | Perä vaeltaa tai yrittää ohi | Jarrujakoa 2 %-yks. eteen ● | Moottorijarrulukko ylös, takatoe +0,1 |
| Jarrutus mutkaan | Keula sukeltaa ja lyö pohjaan | Etujousen pituus +4 mm | Etujousi tai etu slow bump ylös |
| Sisääntulo | Auto kääntyy laiskasti | Etuvakaaja alas tai takavakaaja ylös | Etu slow bump alas, etucamber −0,5° |
| Sisääntulo | Perä lähtee heti käännössä | Takavakaaja alas | Taka slow rebound alas, jarrujako eteen |
| Keskikohta | Tasainen aliohjaus pitkässä mutkassa | Siirrä vakaajajakoa taakse | Rengaskoko tai etuakselin raide |
| Keskikohta, kova vauhti | Perä irtoaa yllättäen | Siirrä vakaajajakoa eteen akselivälin mukaan ● | Leveämpi takaraide |
| Ulostulo | Keula työntää kaasulla nopeassa mutkassa | Lisää etujousen pituutta ● | Etujousi alas ◐ |
| Ulostulo | Perä pyörähtää kaasulla | Diffin preload ja kaasulukko alas (taka-akselilla ei alle 0,22) | Takavakaaja alas |
| Ulostulo | Sisäpyörä sutii | Kaasulukko ylös | Takajousi tai takapituus ylös, takacamber kohti nollaa |
| Suora | Rajoitin tulee ennen jarrutuspistettä tai auto ei kiihdy | Loppuvälitys | Rengaskoko (säde muuttaa välitystä) |
| Kuopat, reunat ja gutterit | Auto pomppii tai heittää pientareen yli | Lisää jousen pituutta | Fast bump alas, jousi alas |
| Kuopat, reunat ja gutterit | Auto jää huojumaan kuopan jälkeen | Slow rebound ylös | Fast rebound ylös |

Jos sama oire näkyy useassa vaiheessa, syy on yleensä vakaajajako tai diffi, ei yksittäinen vaimennin.

## Oman tuntuman haku

Nopein setup ei ole kaikille sama, koska kuljettaja ajaa sitä rajalla. Hae ensin tasapaino, jossa auto ei yllätä, ja säädä sitten tuntuma omaan tyyliisi. Kun kaksi vaihtoehtoa ovat noin 0,5 s:n sisällä, pidä hallittavampi: vähemmillä virheillä se on rajalla nopeampi.

**Tuntuman säätimet:**

| Haluat | Muuta | Hinta |
| --- | --- | --- |
| Enemmän kiertoa jarrulla | Jarrujako taakse, moottorijarrulukko alas | Perä voi lähteä jarrutuksessa. |
| Vakaamman sisäänmenon | Jarrujako eteen, moottorijarrulukko ylös | Auto aliohjaa jarrulla. |
| Terävämmän vasteen | Slow-vaimentimet ylös, vakaajat jäykemmiksi samalla jaolla | Auto on kuopissa hermostuneempi. |
| Pehmeämmän ja ennustettavamman | Slow-vaimentimet ja jouset alas, enemmän joustovaraa | Siirtymät laiskistuvat. |
| Ulostulon, jossa perä auttaa kääntämään | Kaasulukko ja preload ylös | Perä lähtee helpommin kaasulla. |
| Suoran ulostulon | Preload alas, vakaajajako eteen | Auto työntää enemmän kaasulla. |

**Jos jarrutat syvälle mutkaan, käytät on/off-kaasua ja ajat pientareiden ja guttereiden yli:** jarrujako on silloin tärkein kiertosäädin, ja matala moottorijarrulukko estää sitä taistelemasta jarrukiertoa vastaan ●. Vakaus tulee silloin vakaajajaosta, ei diffistä. Jätä jousitukseen joustovaraa pientareille ja guttereille ja pidä fast-vaimennus maltillisena. On/off-kaasulla maltillinen preload ja kaasulukko hidastavat luiston kasvua ◐.

## Loppuvinkki

Aloita uusi auto Tougen **perusalustasta** (Säädä › Säädä › Alusta) ◐. Aja muutama kierros ja kirjaa vaihe, jossa auto ei tee mitä haluat. Korjaa yksi oire kerrallaan hakemiston ensisijaisella muutoksella, ja kun auto on tasapainossa, siirry tuntumaan.

Nämä pitivät jokaisessa kokeessa:

1. **Vakaajajako tulee ennen kaikkea muuta.** Yksi jaon korjaus ratkaisee usein useita oireita kerralla.
2. **Joustovara tulee ennen matalaa koria.** Lisää jousen pituutta on tehnyt autosta sekunteja nopeamman, vaikka painopiste nousi.
3. **Kaasulukko ei saa olla liian matala.** Simulaatiomallissa 0 oli selvästi hitain, ja 0,24–0,30 taka-akselilla on toiminut pelissä; nelivetoautossa etuakselilla voi mennä 0,1:een asti. Sen yläpuolella ero on lähinnä tuntumaa.

**Mitä simulaatio näytti ◐** (Tougen malli, ei testattu pelissä): build ratkaisi eniten, sitten tasapaino ja viimeisenä diffi. Alavoima, massa ja rengaskoko muuttivat kierrosta 2–18 s, kun taas alustasäädöt järkevästä lähtökohdasta jäivät alle sekunnin (poikkeus oli hyvin pehmeä takavakaaja, 3,7 s hitaampi). Enemmän alavoimaa molemmille akseleille oli 2,8 s nopeampi; enemmän vain taakse 1,4 s hitaampi (aliohjaus keskinopeissa mutkissa) ja vain eteen 0,6 s nopeampi. 50 kg vähemmän massaa oli 2,1 s nopeampi. Tasapainomuutokset kyllästyvät eivätkä summaudu. Noin 15 %:n loppuvälitysalue pysyi 0,3 s:n sisällä.

## Varmistamatta

- Vivun koot tulevat eri autoista, eri lähtösetupeista ja osin simulaatiosta. Ne kertovat järjestyksen, eivät sitä, paljonko juuri sinun autosi hyötyy.
- Kaasulukon alaraja on ristiriitainen: yksi malli piti alle 0,25:ttä hitaana, neulakoe ei, toinen koe piti 0,10:tä hitaana, ja uudempi luistokykyinen kuljettaja näki 0,10–1,0 kierroksella kohinana ja tiukimmassa neulassa 0,15 nopeimpana. Pelissä toiminut taka-akselin alue 0,24–0,30 (nelivedon etuakselilla alaraja on 0,1) on turvallinen alue.
- Vaimentimien vaikutus aikaan on simulaatiomallissa pieni mutta tuntumaan iso. Simulaatio ei mallinna kuljettajan luottamusta.
- Tuntuman säätimet on johdettu aiheluvuista ja oikean auton teoriasta. Niitä ei ole testattu yhtenä kokonaisuutena.
- 0,8 s:n ajojen välinen hajonta on yhdestä sarjasta yhdellä autolla ja reitillä. Muualla se voi olla erilainen.

---

← [Johdanto](README.md) · [Sisältö](README.md) · [Renkaat](tyres.md) →

<sub>Project Touge on epävirallinen, fanien tekemä työkalu CarX Streetiin. Se ei ole CarX Technologiesin tuote.</sub>
