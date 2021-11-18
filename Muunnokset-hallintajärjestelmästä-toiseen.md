## Alkuperäinen taulu SQLite
Tietotyypit ja muut tuotekohtaiset ominaisuudet muunnetaan esim. Visual Studio Coden editorilla. Seuraavassa koodikatkelmassa on SQLiten hallintajärjestelmästä tuotettu SQL-skrpiti taulun luonnista:

```sql
CREATE TABLE IF NOT EXISTS "tyokalu" (
	"tyokalukoodi"	INTEGER,
	"nimike"	TEXT NOT NULL,
	"merkki"	TEXT NOT NULL,
	"malli"	TEXT NOT NULL,
	"paivavuokra"	NUMERIC NOT NULL,
	PRIMARY KEY("tyokalukoodi" AUTOINCREMENT)
);
```
Tietotyyppien nimet on muutettu `Change All Occurences`-toiminnolla PostgreSQL:n tietotyypeiksi. Perusavain on määritelty suoraan luontikomentoon
 ```sql
CREATE TABLE  "tyokalu" (
	"tyokalukoodi"	SERIAL PRIMARY KEY,
	"nimike"	CHARACTER VARYING NOT NULL,
	"merkki"	CHARACTER VARYING NOT NULL,
	"malli"	CHARACTER VARYING NOT NULL,
	"paivavuokra"	REAL NOT NULL,
	
);
```
Perusavain voidaan myös määritellä erikseen rajoitteena:
 ```sql
CREATE TABLE  "tyokalu" (
	"tyokalukoodi"	SERIAL,
	"nimike"	CHARACTER VARYING NOT NULL,
	"merkki"	CHARACTER VARYING NOT NULL,
	"malli"	CHARACTER VARYING NOT NULL,
	"paivavuokra"	REAL NOT NULL,
         CONSTRAINT tyokalu_pk PRIMARY KEY("tyokalukoodi")
```
Koska tietokantaobjektien nimissä ei ole välilyöntejä, lainausmerkit voitaisiin jättää pois.