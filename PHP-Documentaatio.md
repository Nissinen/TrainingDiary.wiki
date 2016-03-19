### PHP-Documentaatio

#Kohdatut ongelmat

## Käyttäjän autentikointi
CakePHP:n autentikointia käyttäessä sisäänkirjautumisen yhteydessä ongelmia. Sisäänkirjautuessa vain osa luoduista käyttäjistä toimi.

####Ratkaisu
CakePHP:n salasanan hash funktio tekee hashauksen 255 VARCHAR mukaan, kun käyttämässämme tietokanta taulussa salasanan pituus oli max 50. Jolloin hashauksesta tulleen salasanan on mahdollista muodostua väärin, eli syötetty salasana ei täsmääkkään hashattuun salasanaan purkamisen jälkeen. Päätimme vaihtaa salasanan pituudeksi 255.