# Sovelluksen vaatimat kirjostot ja moduulit

Sovellus käyttää Qt:n työkalujea käyttöliittymän muodostamiseen. Ne asennetaan komennolla `pip install PySide6`.

Tietokantayhteyksien muodostamiseen ja transaktioihin käytetään Psycopg-kirjostoa, joka asennetaan komennolla: `pip install psycopg2`

Sovellus käyttää TiVi20oa:n aiemmin luomia moduuleja. Ne ilmenevät seuraavasta taulukosta:

| Moduuli | Käyttötarkoitus |
|---|---|
`dbOperations.py` | Tietokantaobjektien käsittely
`jotain.py` | Malline pääohjelmalle