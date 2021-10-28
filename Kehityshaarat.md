# Kehitystyön hallinta
Kun työskentelet yksin, usein riittää vain yksi tai kaksi haaraa, joihin luodaan koodia. Toimiva koodi tallennetaan yleensä `main`-haaraan ja uutta koodia luodaan ja testataan `development`-haarassa. Kun koodi on testaamalla todettu toimivaksi uusi koodi yhdistetään `main`-haaraan.

Silloin, kun useampia sovelluskehittäjiä luo sovellusta yhdessä, tehdään usein useita haaroja. Jokaiselle sovelluksen osalle (feature) tehdään oma haara `development`-haarasta. Usein sovelluskehittäjä luo omalle koodilleen ensin paikallisen haaran, joka työn valmistuttua yhdistetään etärepositorion vastaavaan haaraan. Kun haaroja on paljon, tarvitaan työkaluja niiden hallintaan. Graafiset työkalut helpottavat kokonaiskuvan hahmottamista.

## Graafiset työkalut
Githubin oma työkalu `network` löytyy `insight`-välilehdeltä.

![Github network-työkalu](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/blob/main/docs/pics/GithubNetwork.png)

Sourcetree on tehokas ja monipuolinen työkalu haarojen hallintaan. Sen voi ladata osoitteesta [https://www.sourcetreeapp.com/](https://www.sourcetreeapp.com/). Seuraavassa kuvassa näkyvät haarat ohjelman näyttäminä.

![Sourcetreen haaranäkymä](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/blob/main/docs/pics/SourceTree.png)

Visualstudio Code:n `Git Graph`-laajennuksella saa haarat näkymään suoraan editorissa. Laajennus mahdollistaa haarojen luonnin ja yhdistämisen.

![haarat vs codesta nähtynä](https://github.com/Raision-seudun-koulutuskuntayhtyma/Tietokannat/blob/main/docs/pics/VSCodei.png)