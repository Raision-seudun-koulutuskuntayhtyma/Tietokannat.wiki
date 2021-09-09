# Relaatiot
SQL-pohjaisissa tietokannoissa taulut liitetään toisiinsa relaatioiden avulla. Tämän tarkoituksena on varmistaa tietokannan tietojen järkevyys. Tästä käytetään nimitystä eheys (integrity). Tarkkaan ottaen taulujen yhteydessä puhutaan viite-eheydestä (referential integrity). Relaatiot syntyvät ns. normalisoinnin tuloksena (normalization). 

Seuraavassa kuvassa on pienen tietokannan käsitemalli:

![Käsitemalli](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/blob/main/docs/pics/Kokok%C3%A4sitemalli.png)

## Relaatiokaavion tulkinta
Relaatiot piirretään taulujen välille käyttäen vakiintunutta kuvaustapaa. Joissakin tietokannan hallintajärjestelmissä käytetään poikkeavia symboleita, mutta niiden käytön oppii nopeasti, kun standardikuvaustapa on tuttu.

![Relaatiosymbolit](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/blob/main/docs/pics/6_symbolintulkinta.png)

1. Yksi (pystyviiva)
2. Nolla (rengas)
3. Monta (haarukka)

## Yksi-yhteen
Yksi-yhteen relaatio on sallittu, mutta tekee tietokannasta monimutkaisemman kuin olisi tarpeen. Seuraavassa kuvassa yksi-yhteen relaatio.

![Yksi-yhteen-relaatio](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/blob/main/docs/pics/1_Yksi-yhteen-liitos.png)

> _Yhdellä asiakkaalla on yksi Y-tunnus_

Relaatio poistetaan ja sijoitetaan viiteavaintaulun sarakkeet perusavaintauluun.

![Purettu yksi-yhteen-liitos](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/blob/main/docs/pics/2_purettu_yksi-yhteen-llitos.png)

## Yksi-moneen
Tämä on relaatio, jota tavoitellaan. Esimerkiksi asiakkaalla on monta yhteyshenkilöä. Yhteyshenkilöiden tiedot sijoitetaan omaan tauluun ja rivit kytketään asiakkaaseen viiteavaimen (foreign key) avulla.

![Yksi-moneen-relaatio](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/blob/main/docs/pics/3_yksi-moneen-liitos.png)

> Yhdellä asiakkaalla on monta yhteyshenkilöä

## Monta-moneen
Monta-moneen-relaatio on kielletty. Se puretaan kahdeksi yksi-moneen-relaatioksi uuden taulun eli ns. välittävän käsitteen avulla.

![monta-moneen-relaatio](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/blob/main/docs/pics/4_monta-moneen-liitos.png)

Seuraavassa kuvassa on esimerkki relaation purkamisesta kahdeksi yksi-moneen relaatioksi:

![Välittävä käsite](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/blob/main/docs/pics/5_valittavakasite.png)

# Liitokset
Kun tietokannasta halutaan tehdä kyselyitä (query), on oikean tulosjoukon (result set) saamiseksi kerrottava, millä tavalla taulut liittyvät toisiinsa. Joissakin tietokannan hallintajärjestelmissä relaatioiden perusteella tehdään automaattisesti liitokset eri taulujen välille. Useimmissa tapauksissa ohjelmoija, joka kirjoittaa kyselyä, joutuu määrittelemään liitosehdot käsin vastaamaan käsitemallin relaatioita. Perusliitostyypit ilmenevät seuraavasta taulukosta:

| Liitos | Käyttötarkoitus |
|---|---|
Sisäliitos (inner join) | tulosjoukkoon tulevat ne rivit molemmista tauluista, joissa hakukriteeri on sama