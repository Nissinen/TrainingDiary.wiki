### PHP-Documentaatio

#Ohjelman suunnittelu, tarkoitus ja kaaviot
Hieman tietoa ohjelman tarkoituksesta, suunnittelusta, käytetystä MVC-mallista, työnjaon jakautumisesta, käyttötarkoituksista ja käytetystä tietokannasta.

[OhjelmistoSuunnittelu](https://github.com/Nissinen/TrainingDiary/wiki/OhjelmistoSuunnittelu)

#### Toteutunut aikataulu

[Aikataulu](https://github.com/Nissinen/TrainingDiary/wiki/Aikataulu)

#Kohdatut ongelmat

## Käyttäjän autentikointi
CakePHP:n autentikointia käyttäessä sisäänkirjautumisen yhteydessä ongelmia. Sisäänkirjautuessa vain osa luoduista käyttäjistä toimi.

####Ratkaisu
CakePHP:n salasanan hash funktio tekee hashauksen 255 VARCHAR mukaan, kun käyttämässämme tietokanta taulussa salasanan pituus oli max 50. Jolloin hashauksesta tulleen salasanan on mahdollista muodostua väärin, eli syötetty salasana ei täsmääkkään hashattuun salasanaan purkamisen jälkeen. Päätimme vaihtaa salasanan pituudeksi 255.

## Liikevalikko
Liikevalikossa näkyy tällähetkellä kaikkien käyttäjien liikkeet ja olisi suotavaa, että tässä valikossa näkyisi vain käyttäjäkohtaiset liikkeet.

####Ratkaisu
Ratkaisu olisi linkittää liikkeet tietokannassa suoraan käyttäjään. Huomasimme virheen päivää ennen harjoitustyön palautusta, joten emme lähteneet muokkaamaan tietokantaa.

#Toteutuneet toiminnot ja kehitysideat

### Toteutunut ulkoasu

####Etusivu

![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/frontpage.png)

####Login

![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/loginvalmis.png)

####MyProfile

![](https://github.com/Nissinen/TrainingDiary/blob/master/kuvat/myprofile.png)


####Toteutuneet toiminnot

    -Käyttäjätilit
    -Treeninluominen
    -Käyttäjien oikeudet
    -Muiden treenien selaaminen
    -Siisti ulkoasu
    -Hyvä käytettävyys
    -Tulosten kirjaaminen

####Kehitysideoita

    -Testaus suuremmassa mittakaavassa
    -Mahdollisten virheiden korjaaminen
    -Treenin kopioiminen toiselta käyttäjältä omalleen

#Arvio projektista
Projekti on ollut hyvin opettavainen, sillä CakePHP 3 oli meille molemmille uusi aluevaltaus. Haasteellisinta oli päästä alkuun, sillä controllerien, modelien ja näkymien pyörittelyssä meni alussa helposti sormi suuhun. Kuitenkin toiminnan oivallettua on CakePHP 3 erinomainen työkalu tähän projektiin. Toteutimme kaikki suunnittelemamme toiminnot ja olemme erittäin tyytyväisiä lopputulokseen. Olemme testanneet ohjelmaa ja korjanneet löytämämme virheet. Mielestämme TrainingDiary on hyvin toimiva ja laaja harjoitustyö, jossa on käytetty monipuolisesti erilaisia ominaisuuksia. Tästä syystä antaisin harjoitustyölle arvosanan 4,5 tai jopa 4,75.