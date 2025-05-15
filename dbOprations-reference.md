# DBOPERATIONS-module
`dbOperations.py` on moduli, joka tarjoaa perudtyökalut tietonannan objektien käyttämiseen. Se sisältää seuraavat luokat:
 
| Luokka | Käyttötarkoitus |
|---|---|
`DbCaonnectio` | Muodostaa yhteyden tietokantaan ja mahdollistaa datan CRUD-operaatiot (Create, Read, Update)


## xxx-luokka
Luokan avulla yhteysolio, jonko metodien avulla voidaan lisätä, lukea, muokata ja poistaa tietoja tietokannan tauluista.

### Muodostin

Konstruktorimetodi `dbconnection = DbConnection(settingsDictionary)`, jossa _settingDictinary_ on tietokannan yhteysmerkkijonoon tarvittavat tiedot avain-arvo-pareina.

Esimerkki:

`` python
    settingsDictionary = {'server': 'localhost',
                      'port': '5433',
                      'database': 'testaus',
                      'userName': 'postgres',
                      'password': 'Q2werty'}
    dbconnection = DbConnection(settingsDictionary)
    
```

### Ominaisuudet

### Metodit

