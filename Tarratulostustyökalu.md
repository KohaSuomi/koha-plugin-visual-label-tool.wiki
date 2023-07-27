## 1. Määrittely

### 1.1 Lomakepohjat

Tarratulostusyökalussa on käytettävissä erilaisia lomakepohjia kuten A4-arkki ja tarrarulla. Nämä määritetään paikassa x.

### 1.2 Tarrapohjat

Kun lomakepohjat on määritetty, pystyy työkalun ylläpidossa luomaan tarrapohjia. Mene Ylläpito -> Liitännäiset -> Tarratulostustyökalu -> Toiminnot -> Määrittely


Valitse _Luo uusi_ -valikosta sopiva lomakepohja.

![tarratulostus](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/assets/33121325/7a8251fa-9c31-4a8e-8da5-ff634560812c)

Anna uudelle pohjalle nimi ja määritä koko ja marginaalit.

![tarratulostus1](https://github.com/KohaSuomi/koha-plugin-visual-label-tool/assets/33121325/004567c2-70d7-4d43-aacb-fd60d47d02d4)

Määrittele _Tarran kentät_ -osiossa tarralle tulevat elementit ja niiden sijainti tarralla.

_Uusi kenttä_ -valikosta voit tehdä seuraavat valinnat:

1. items.barcode => Lukijan luettava viivakoodi
2. items.barcodevalue => Viivakoodi numeroina/kirjaimina
3. items.branchname => Kotikirjaston nimi (ei koodi)
4. items.itemcallnumber => Niteen signum
5. items.location => LOC-arvon kuvaus eli hyllypaikan nimi selkokielisenä
6. items.permanent_location => Nidetaulusta permanent_location-kentän tieto
7. items.subloc => Hyllytarkenteen kuvaus eli nimi selkokielisenä
8. items.sub_location => Hyllytarkenteen tunnus items-taulusta
5. items.signumYKL => YKL code from itemcallnumber
6. items.signumLoc => Location from itemcallnumber
7. items.signumHeading => Main heading from itemcallnumber
8. marc.title => 245$a && 245$b && 245$p && 245$n || 111$a || 130$a
9. marc.author => (942$i || 100$a) && (100$c || 110$a || 111$a)
10. marc.unititle => 130$a && 130$l
11. marc.description => 300$a && 300$e && 347$b
12. marc.publication => 260$c || 264$c
13. marc.volume => 262$a || 049$a
14. custom-kentällä pystyt lisäämään minkä tahansa haluamasi MARC-kentän ja yhdistelemään niitä AND/OR-ehdoilla käyttäen &&/|| -merkkejä.

3. Define label's fields on fields tab.
   You can choose from the list or create a custom field where you can add fields with subfields.
   The custom fields can be combined with AND/OR (&&/||)

   Predefined fields that are not in the tables:

   1. items.barcode => Readable barcode
   2. items.barcodevalue => Only numbers
   3. items.branchname => Homebranch's description in branches table
   4. items.location => LOC description from authorised values
   5. items.signumYKL => YKL code from itemcallnumber
   6. items.signumLoc => Location from itemcallnumber
   7. items.signumHeading => Main heading from itemcallnumber
   8. marc.title => 245$a && 245$b && 245$p && 245$n || 111$a || 130$a
   9. marc.author => (942$i || 100$a) && (100$c || 110$a || 111$a)
   10. marc.unititle => 130$a && 130$l
   11. marc.description => 300$a && 300$e && 347$b
   12. marc.publication => 260$c || 264$c
   13. marc.volume => 262$a || 049$a

![Screenshot4](assets/img/Screenshot2022-04-05at12-07-20.png)

4. Define signum and fields

![Screenshot5](assets/img/Screenshot2022-04-05at12-07-03.png)

5. The fields will appear to label preview and when the postion is changed the field will move on the preview.

![Screenshot6](assets/img/Screenshot2022-04-05at12-06-32.png)

6. Print a test label sheet. The configurations have to be saved to get the newest changes. You can modify top and left margins of the print from topbar, those apply only in the printing view.
   For the test sheet the plugin fetches the first item from the database and fills fields.

![Screenshot6](assets/img/Screenshot2022-04-22at11-49-56.png)