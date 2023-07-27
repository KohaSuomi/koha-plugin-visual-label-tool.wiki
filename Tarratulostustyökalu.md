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
10. items.cn_source => Luokitusjärjestelmä koodina
11. items.cn_sort => Luokka ja pääsana
12. items.enumchron => Kausijulkaisun numerointi
13. items.signumYKL => Poimii itemcallnumber-kentästä luokan
14. items.signumLoc => Poimii itemcallnumber-kentästä hyllypaikan
15. items.signumHeading => Poimii itemcallnumber-kentästä pääsanan
16. biblio-taulun kaikki kentät
17. biblioitems-taulun kaikki kentät
18. marc.title => 245$a && 245$b && 245$p && 245$n || 111$a || 130$a
19. marc.author => (942$i || 100$a) && (100$c || 110$a || 111$a)
20. marc.unititle => 130$a && 130$l
21. marc.description => 300$a && 300$e && 347$b
22. marc.publication => 260$c || 264$c
23. marc.volume => 262$a || 049$a
24. custom-kentällä pystyt lisäämään minkä tahansa haluamasi MARC-kentän ja yhdistelemään niitä AND/OR-ehdoilla käyttäen &&/|| -merkkejä. Lisää haluamasi kentät Nimi-kenttään muodossa _245$a && 245$b && 245$p && 245$n || 111$a || 130$a_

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

### 2. Olemassa olevien tarrapohjien muokkaus

Olemassa olevia tarrapohjia voi muokata valitsemalla haluamansa tarrapohja ja sieltä sitten tarvittava kenttä. Muutokset tallennetaan _Päivitä_napilla.

### 3. Tarrapohjan poistaminen

Tarrapohjia voi myös poistaa. Se onnistuu, kun valitsee ensin pohjan ja valitsee sitten yläpalkista _Poista_.



![Screenshot4](assets/img/Screenshot2022-04-05at12-07-20.png)

4. Define signum and fields

![Screenshot5](assets/img/Screenshot2022-04-05at12-07-03.png)

5. The fields will appear to label preview and when the postion is changed the field will move on the preview.

![Screenshot6](assets/img/Screenshot2022-04-05at12-06-32.png)

6. Print a test label sheet. The configurations have to be saved to get the newest changes. You can modify top and left margins of the print from topbar, those apply only in the printing view.
   For the test sheet the plugin fetches the first item from the database and fills fields.

![Screenshot6](assets/img/Screenshot2022-04-22at11-49-56.png)