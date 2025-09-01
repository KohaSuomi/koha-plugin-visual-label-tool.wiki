## 1. Määrittely

### 1.1 Lomakepohjat

Tarratulostusyökalussa on käytettävissä erilaisia lomakepohjia kuten A4-arkki ja tarrarulla. Nämä määritetään paikassa x.

### 1.2 Tarrapohjien luonti

Kun lomakepohjat on määritetty, pystyy työkalun ylläpidossa luomaan tarrapohjia. Mene Ylläpito -> Liitännäiset -> Tarratulostustyökalu -> Toiminnot -> Määrittely


Valitse _Luo uusi_ -valikosta sopiva lomakepohja.

![tarratulostus](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/assets/33121325/7a8251fa-9c31-4a8e-8da5-ff634560812c)

Anna uudelle pohjalle nimi ja määritä koko ja marginaalit.

![tarratulostus1](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/assets/33121325/004567c2-70d7-4d43-aacb-fd60d47d02d4)

#### 1.2.1 Tarran kentät

Määrittele _Tarran kentät_ -osiossa tarralle tulevat elementit ja niiden sijainti tarralla.


![tarratulostus2](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/assets/33121325/ba2062d8-6ccc-4535-ab6b-6a87a8d485c3)

_Uusi kenttä_ -valikosta voit tehdä seuraavat valinnat:

1. items.barcode => Lukijan luettava viivakoodi
2. items.barcodevalue => Viivakoodi numeroina/kirjaimina
3. items.branchname => Kotikirjaston nimi (ei koodi)
4. items.itemcallnumber => Niteen signum
5. items.location => LOC-arvon kuvaus eli hyllypaikan nimi selkokielisenä
6. items.permanent_location => Nidetaulusta permanent_location-kentän tieto
7. items.subloc => Hyllytarkenteen kuvaus eli nimi selkokielisenä
8. items.sub_location => Hyllytarkenteen tunnus items-taulusta
9. items.ccode => Kokoelmakoodi koodina
10. items.collection => Kokoelmakoodi selkokielisenä
11. items.cn_source => Luokitusjärjestelmä koodina
12. items.cn_sort => Luokka ja pääsana
13. items.enumchron => Kausijulkaisun numerointi
14. items.signumYKL => Poimii itemcallnumber-kentästä luokan
15. items.signumLoc => Poimii itemcallnumber-kentästä hyllypaikan
16. items.signumHeading => Poimii itemcallnumber-kentästä pääsanan
17. biblio-taulun kaikki kentät
18. biblioitems-taulun kaikki kentät
19. marc.title => 245$a && 245$b && 245$p && 245$n || 111$a || 130$a
20. marc.author => (942$i || 100$a) && (100$c || 110$a || 111$a)
21. marc.unititle => 130$a && 130$l
22. marc.description => 300$a && 300$e && 347$b
23. marc.publication => 260$c || 264$c
24. marc.volume => 262$a || 049$a
25. custom-kentällä pystyt lisäämään minkä tahansa haluamasi MARC-kentän ja yhdistelemään niitä AND/OR-ehdoilla käyttäen &&/|| -merkkejä. Lisää haluamasi kentät Nimi-kenttään muodossa _245$a && 245$b && 245$p && 245$n || 111$a || 130$a_

Voit määrittää tekstin sijainnin Ylhäältä, Alhaalta, Vasemmalta ja Oikealta. Kokeile eri vaihtoehtoja saavuttaaksesi sopivan aseman tekstille.


![tarratulostus3](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/assets/33121325/1669a497-0a1f-4d1a-8d95-1a5e14a2bbd8)

Voit myös valita tekstille kirjasimen, paksuuden, koon sekä rivityksen.

Kentän korkeudella voi määrittää xxx

Ylivuodon näkyvyys xxx

Kentän leveydellä voi määrittää tekstille maksimileveyden, jonka jälkeen teksti katkaistaan.

Poista-napista voit poistaa jo määritetyn kentän tarrapohjalta.

Muutokset tallennetaan _Päivitä_-napilla.

#### 1.2.2 Signum-tarra

Jos haluat lisätä tarralle myös signum-tarran, valtise _Lisää signum_.

Sen jälkeen myös signum-tarralle määritetään tarran koko ja marginaalit kuten yllä tarroille.

Signum kentät -osiossa määritetään, mitkä kentät signum-tarralle tulostuu. Valikossa on valittavana samat vaihtoehdot kuin Tarran kentät -osiossa. Signumia varten on kolme erityiskenttää:

items.signumYKL => poimii itemcallnumber-kentästä luokan
items.signumLoc => poimii itemcallnumber-kentästä hyllypaikan
items.signumHeading => poimii itemcallnumber-kentästä pääsanan

Signum-tarrojen kenttien sijainti, koko, kirjasin yms. määritykset tehdään samalla tavalla kuin tarran kentille.

#### 1.2.3 Tulosta testi

Voit testata, miltä tarra näyttää valitsemalla yläpalkista _Tulosta testi_.
![tarratulostus4](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/assets/33121325/64ffc638-eaa0-46ed-b0b8-f59a1a16c0eb)

Jo esikatselusta näkee pitkälle, miltä tarra näyttää, mutta _Tulosta_-napilla saa muodostettu pdf-tiedoston, jonka voi sitten tulostaa haluamalleen tulostimelle.
![tarratulostus5](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/assets/33121325/47520fef-ba93-4fda-9c84-cbfbc9b79cc1)

_Ylämarginaalia_ ja _vasenta marginaalia_ voi säätää vielä esikatselussa. Ne vaikuttavat vain esikatseluun ja luotavaan pdf-tiedostoon. Näillä tarrojen tulostaja voi tehdä pientä hienosäätöä tarvittaessa.

### 1.3 Olemassa olevien tarrapohjien muokkaus

Olemassa olevia tarrapohjia voi muokata valitsemalla haluamansa tarrapohja ja sieltä sitten tarvittava kenttä. Muutokset tallennetaan _Päivitä_napilla.

### 1.4 Tarrapohjan poistaminen

Tarrapohjia voi myös poistaa. Se onnistuu, kun valitsee ensin pohjan ja valitsee sitten yläpalkista _Poista_.

### 1.5 Tarrapohjan kopiointi

Tarrapohjan voi kopioida viemällä se JSON-muotoon ja tuomalla se joko samaan tietokantaan tai toiseen tietokantaan. Esimerkiksi testikannasta voi kopioida tarrapohjan tuotantokantaan.

Tarrapohjan voi viedä, kun valitsee ensin halutun tarrapohjan ja valitsee sitten _Vie_. Tietokoneelle tallentuu .json-muotoinen tiedosto.

<img width="719" height="74" alt="kuva" src="https://github.com/user-attachments/assets/9e0025e9-dac3-4d53-adbb-722c80ce1c25" />

Luo sitten haluamaasi tietokantaan uusi tarrapohja, jonka lomakepohja vastaa vietyä (tai haluamaasi) tarrapohjaa (esim. A4/14). Valitse _Tuo_ ja sitten koneelta .json-muotoinen tiedosto. Tarrapohjan tiedot tuodaan juuri lisättyyn tarrapohjaan.

Muista nimetä tarrapohja uusiksi, tee tarvittavat muut muutokset ja tallenna tarrapohja.