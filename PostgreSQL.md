# Asennus
Suositeltu Windows-asennuspaketti löytyy osoitteesta [https://www.postgresql.org/download/windows/](https://www.postgresql.org/download/windows/)

Asennushakemisto on `C:\Program Files\PostgreSQL\10` ja datahakemisto on `C:\Program Files\PostgreSQL\10\data`

Versio 10.18 (viimeisin viralliseti Windows 10:lle tuettu)
`Postgres`-käyttäjän salasana `Q2werty`
Palvelin kuuntelee TCP-porttia `5432`
Tietokantojen oletusaakkostus (locale) `Finnish, Finland`

| Asetus | Arvo |
|---|---|
Installation Directory | `C:\Program Files\PostgreSQL\10`
Server Installation Directory | `C:\Program Files\PostgreSQL\10`
Data Directory |` C:\Program Files\PostgreSQL\10\data`
Database Port | `5432`
Database Superuser | postgres
Operating System Account | NT AUTHORITY\NetworkService
Database Service |  postgresql-x64-10
Command Line Tools Installation Directory | `C:\Program Files\PostgreSQL\10`
pgAdmin4 Installation Directory | `C:\Program Files\PostgreSQL\10\pgAdmin 4`
Stack Builder Installation Directory | `C:\Program Files\PostgreSQL\10`

### Stackbuilder komponentit
Valitut komponentit:
* Language Pack v. 2
* PGBouncer
* Slony-I
* PostGIS v.3
* Apache web server
* Ajurit (Npgsql, JDBC, ODBC 64)

| Asetus | Arvo |
|---|---|
Web-palvelun hakemisto | `C:\Program Files (x86)\edb\pem\httpd`
 Apache portti | `8080` 
.NET-ajurien asennushakemisto | `C:\Program Files (x86)\PostgreSQL\Npgsql`
JDBC-ajurin hakemisto | `C:\Program Files (x86)\PostgreSQL\pgJDBC`
ODBC-ajurin hakemisto | `C:\Program Files\PostgreSQL\psqlODBC`

## PGAdmin 4

## SQL Power Architect
JDBC-ajurin pitää käydä lisäämässä käsin, jotta yhteyden muodostus tietokantaan onnistuu. Lisäyksen jälkeen SQL Power Architect on käynnistettävä uudelleen.

![v1](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/blob/main/docs/pics/Architect1.png)

Avaa `Connection`-valikko (1) ja siirry `Database Connection Manager`-ikkunaan (2)

![v2](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/blob/main/docs/pics/Architect2.png)

Valitse `JDBC Drivers` (1)

![v3](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/blob/main/docs/pics/Architect%203.png)

Valitse palvelinalustaksi `PostgreSQL` (1), lisää ajurin sisältämä JAR-paketti `Add JAR`- painikkeella (2). Mahdolliset vanhat ajurit näkyvät alakentässä (3).

![v4](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/blob/main/docs/pics/Architect4.png)

Valitaan dokumentaation mukaisesta hakemistosta käytössä olevaa `Java`-versiota vastaava ajuri (1).