# DBOPERATIONS-module
`dbOperations.py` on moduli,  joka tarjoaa perustyökalut tietonannan objektien käyttämiseen. Moduuli perustuu `PsycoPG2`-kirjastoon.Se sisältää seuraavat luokat:
 
| Luokka | Käyttötarkoitus |
|---|---|
`DbCaonnectio` | Muodostaa yhteyden tietokantaan ja mahdollistaa datan CRUD-operaatiot (Create, Read, Update)


## xxx-luokka
Luokan avulla yhteysolio, jonko metodien avulla voidaan lisätä, lukea, muokata ja poistaa tietoja tietokannan tauluista.

### Muodostin

Konstruktorimetodi `dbconnection = DbConnection(settingsDictionary)`, jossa _settingDictinary_ on tietokannan yhteysmerkkijonoon tarvittavat tiedot avain-arvo-pareina.

Esimerkki:

```python
    settingsDictionary = {'server': 'localhost',
                      'port': '5433',
                      'database': 'testaus',
                      'userName': 'postgres',
                      'password': 'Q2werty'}
    dbconnection = DbConnection(settingsDictionary)
    
```
Palvelimen nimenä `server` voi käyttää palvelimen nimeä tai IP-osoitetta. 
### Ominaisuudet

| Ominaisuus (kenttä) | Sisältö |
|---|---|
 `self.server` | Palvelimen nimi tai IP-osoite
 `self.port` | Palvelimen käyttämä porttinumero
 `self.databaseName` | Tietokannan nimi
 `self.userName` | Käyttäjätunnus
 `self.password` | Tunnukseen liitetty salasana
 `self.connectionString` | Edellisistä tiedoista muodostettu yheysmerkkijono

### Metodit

Luokasta muodostetuilla olioilla on seuraavat metodit

Metodit:

* `addToTable(self, table: str, data: dict) -> None` : Lisää tauluun table tiedot sanakirjasta dict

* `deleteRowsFromTable(self, table, criteriaColumn, criteriaValue) -> None` : Poistaa taulusta table rivit , joissa sarakkeen criteriaColumn arvo on_criteriaValue_

* `filterColumsFromTable(self, table: str, columns: list, filter:str) -> list | None` : Lukee taulusta _table_ ehdot _criteria_ täyttävät rivi _colums_ 

* `getPgTimestamp(self) -> str` : Hakee tietokantapalvelimelta aikaleiman ja muuntaa sen Python-muotoon

* `modifyTableData(self, table: str, column: str, newValue, criteriaColumn: str, criteriaValue) -> None` : Muokataan taulun table sarakkeen colunm arvoksi newValue, kun ehtosarkkeen criteriaColumn arvona on criteriaValue

* `readAllColumnsFromTable(self, table: str) -> list | None` : Lukee taulun table kaikkien sarakkeiden tiedot

* `readColumsFromTable(self, table: str, columns: list) -> list`:  Lukee taulusta table listana columns annettujen sarakkeiden tiedot

* `updateBinaryField(self, table: str, column: str, criteriaColumn: str, criteriaValue, data) -> None` : Päivitetään taulun table binäärisaraketta column, kun ehtosarakkeen criteriaColumn arvona on criteriaValue, binääritieto on data-argumenttina

### addToTable
`addToTable(self, table: str, data: dict)`-metodilla lisätään sanakirjan tiedot taulun uudeksi tietueeksi. Sanakirjan avaimet ovat samat kuin taulun sarakkeiden nimet. Seuraavassa esimerkissä lisätään tauluun `asiakas` sarakkeiden `etunimi` ja ?`sukunimi` arvot

```python
settingsDictionary = {'server': 'localhost',
                      'port': '5432',
                      'database': 'testaus',
                      'userName': 'postgres',
                      'password': 'Q2werty7'}

dbOperation = dbOperations.DbConnection(settingsDictionary)
dbOperation.addToTable('asiakas', {'etunimi': 'Erkki', 'sukunimi': 'Esimerkki'})
```

### readAllColumnsFromTables
Metodi palauttaa listan (list), jonka jäseninä on monikoita (tuple)

```python
dbConnection2 = dbOperations.DbConnection(settingsDictionary)
asiakasLista = dbConnection2.readAllColumnsFromTable('asiakas')
print(asiakasLista)
```

Esimerkin koodi tulostaa seuraavat tiedot: `[('Erkki', 'Esimerkki'), ('Essi', 'Esimerkki')]

### updateBinaryField
updateBinaryField(self, table: str, column: str, criteriaColumn: str, criteriaValue, data)-metodin avulla päivitetään binääritietoja sisältävää saraketta. Binääritietona (data) voi olla esim. kuvatiedosto tai äänitiedosto. Psycopg2-kirjasto tallentaa tiedot aina monikkoina. Metodia käytettäessä ei tarvitse käyttää monikoita. Sisäisesti metodi käyttää monikkoa seuraavalla tavalla:

```python
# Määritellään f-stringin avulla lopullinen SQL-lause, paikkamerkki %s korvautuu binääritiedolla data
sqlClause = f'UPDATE {table} SET  {column} = %s WHERE {criteriaColumn} = {criteriaValue}'

# Suoritetaan SQL-lause ja lisätään data-muuttuja monikkona käyttäen sulkuja ja pilkkua
cursor.execute(sqlClause, (data,))
```
Seuraavassa esimerkissä päivitetään auton kuva auto-taulussa, jonka rekisterinumero on XYZ-123. Auton kuva on luettu muuttujaan pictureData

```python
numberPlate = 'XYZ-123'
dbConnection3 = dbOperations.DbConnection(settingsDictionary)
dbConnection3.updateBinaryField('auto', 'kuva', 'rekisterinumero', f"'{numberPlate}'", pictureData)
```
Huomaa, että esimerkissä rekisterinumeron pitää olla SQL-merkkijono, jossa on puolilainausmerkit.
