#Ohjelmisto Suunnittelu

## Ohjelman tarkoitus

Kuntosaliharjoittelun tyypillinen ongelma on treeniohjelman unohtaminen tai hukkaaminen, sillä ohjelmaa tulisi noudattaa mahdollisimman tarkasti, jotta kehitys olisi maksimaalista. Kuitenkin treeniohjelman unohtaminen johtaa ulkomuistista tekemiseen, jolloin ohjelmaa toteutetaan vain sinnepäin. Lisäksi treenitulosten kirjaaminen harjoittelun jälkeen edistää mm. motivaatiota ja helpottaa harjoittelun seurantaa. Eli erilaisia papereita kertyy helposti hyvinkin paljon. Tähän ratkaisuksi päätimme kehittää TrainingDiaryn, jonne on mahdollista tallentaa treeniohjelmat ja tulokset. Edellämainittuja voidaan tarkastella internetin välityksellä, jolloin kyseistä ongelmaa ei pääse muodostumaan.

##Projektisuunnitelma
Sunnittelimme työnjaon jakautuvan seuraavanlaisesti (toteutunut ajankäyttö löytyy alempaa aikataulu osiosta):

####Yhteistä:

    - Tietokannan rakenteen ja taulujen hahmottelu 6h
    - Ohjelmiston toiminnan ja rakenteen suunnittelu 8h
    - Käytettävät ympäristöt 2h
    - Ohjelman kuvaus 2h
    - Prototyypin hahmottelu 2h
    - Projektisuunnitelma ja vastuiden jakaminen 2h
    - Documentaatio 8h
    - Yhteensä: 30h

####Olli:

    - Ohjelmistosuunnittelu
        - Use cases ja user stories 1h
        - Käsitemallit 1h
        - Luokkakaavio 1h
        - Kokonaisarkkitehtuurin kuvaus 1h

    - Tietokannat
        - Taulujen linkitykset 2h

    - PHP
        - Cakephp 3 MVC malliin tutustuminen 8h
        - Login / Logout 2h
        - Tietokantataulujen linkittely 4h
        - Ulkoasu 6h

    - Yhteensä 26h

####Mikko:

    - Ohjelmistosuunnittelu
        - MVC mallin kuvaus 1h
        - E&R kaavio tietokannasta 1h
        - Sekvenssikaavio 1h

    - Tietokannat
        - Insert lausekkeet 2h

    - PHP
        - Cakephp 3 MVC malliin tutustuminen 8h
        - Käyttäjä oikeuksien ja näkymien tarkistus 8h
        - Tietokannan kanssa kommunikointi 6h
        - Syötetyn salasanan hashaus 2h

    - Yhteensä 29h

##Aikataulu
Löytyy wikin juuresta tai:

[Aikataulu](Aikataulu)

##Kaaviot

### Prototyypin mallinnus
Yritimme prototyyppejä muodostaessa pitää linjauksen mahdollisimman selkeänä ja helppokäyttöisenä. Login näkymä ilman mitään ylimääräisiä häiriötekijöitä. Käyttöliittymässä käyttäjän on loogisessa järjestyksessä mahdollista luoda harjoituksia, esim. Luo harjoitus -> Luo liikkeet -> Anna liikkeille liiketiedot. Pyrimme piilottamaan ylimääräiset linkit jotta looginen järjestys pysyisi ja ohjelma olisi helposti käytettävä.

#### Login näkymä
![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/login.png)

#### Käyttäjän näkymä
![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/view.png)

### User case & User story

#### Use caset
Kyseinen usecase kuvastaa ohjelman kokonaistoimintaa, jossa käyttäjä tulee ensimmäistä kertaa sivustolle ja päättää luoda itselleen tilin ja tutkia mitä sivustolla voi tehdä.

![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/usercase.png)

Käyttäjä haluaaa selailla muiden treenejä ja muokata niistä itselleen sopivan.

![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/usecase2.png)

Käyttäjän uuden harjoituksen luominen ja sen tulosten kirjaaminen.

![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/usecase3.png)

#### User story
- Painonnostajana haluan treeniohjelman joka kulkee aina mukanani.
- Personal trainerina haluan asiakkaitteni ohjelmien pysyvän tallessa.
- Kuntoilijana tahdon luoda uuden treeniohjelman reissussa ja tallentaa sen, etten hukkaa sitä.
- Ohjaajana tahdon seurata ohjattavieni treenituloksia.
- Käyttäjänä haluasin tallentaa paperilliset treeniohjelmani nettiin, jotta voin tarkistaa treeniohjelmani treenin aikana.
- Käyttäjänä tahtoisin nähdä treenitulosteni ajankohdat, jotta näkisin onko tulokseni parantuneet. 

### Käsitemalli
![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/kasitemalli.png)

### Luokkakaavio
Kuvassa on alustava luokka kaavio miten eri palaset kommunikoivat keskenään. Ohjelma kuitenkin rakentuu MVC malliin, jolloin mallista riippuen valmiin tuotoksen luokkakaavio tulee eroamaan alustavasta.

![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/luokkakaavio.png)

Alla olevassa kaaviossa on kuvataan, mistä ylemmässä kaaviossa oleva luokka koostuu. Kaaviossa on kyseessä käyttäjä luokka. Jokainen ylemmän kaavion luokka sisältää samanlaiset komponentit kuin alla olevassa kuvassa on kuvattu, paitsi näkymien määrä saattaa vaihdella.

![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/luokkakaavio2.png)

### MVC:n toiminta
Kyseessä on CakePHP 3:n mvc mallin toiminta ja sen toimita järjestys. Tarkoituksena on selventää minkälaisista osista järjestelmä koostuu ja miten ohjelma kommunikoi toisten palasten kanssa.

![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/mvctoimintamalli.png)

### Sekvenssikaavio
Käyttäjä päättää luoda itselleen uuden harjoituksen, mutta haluaa uusia liikkeitä harjoituksiinsa. Joten hän päättää tutkia minkälaisia harjoituksia muilla käyttäjillä on ja hakea niistä motivaatiota uuteen harjoitusohjelmaansa.

![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/sekvenssi.png)

Uuden harjoituksen luominen alusta loppuun

![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/sekvenssi2.png)

### E&R-kaavio
Tietokannan taulujen tarkka rakenne ja taulujen väliset linkitykset.

![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/Tietokannan-ER-malli.png)

### Ohjelman toiminta
Kaaviossa kuvataan kuinka ohjelman etenee sisäänkirjautumisen jälkeen, kun käyttäjä antaa komentoja ohjelmalle. Käyttäjän oikeuksia tarkkaillaan aina muokkauksia ja selauksia tehdessä aina uloskirjautumiseen asti. Kyseessä siis toimintalogiikka karkealla tasolla.

![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/activity.png)