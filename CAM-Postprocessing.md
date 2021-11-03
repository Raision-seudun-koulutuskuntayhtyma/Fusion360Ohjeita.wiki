# FabLab-jyrsinkone
Ennen koneistusta tarvitaan jyrsinkoneelle sopiva jälkikäsittelyä ohjaava tiedosto (post processor), jotta Fusion 360 osaa tuottaa koneelle sopviaa G-koodia. Asetustiedosto `FabLabCNC.cps` löytyy tämän repositorion koodisivulta.

## Jälkikäsittelytiedoston lisääminen

![PostProcessor lisääminen](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/PostLibrary.png)

Manage-työkaluryhmästä (1) voidaan lisätä (2) jälkikäsittelytiedostoja käyttäjän omaan kirjastoon. Jos näytöllä on tarpeeksi tilaa, toiminnon voi valita myös suoraan (3). Toiminto avaa seuraavan ikkunan:

![Tiedoston tuonti kirjastoon](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/PostLibrary2.png)


Valitse `Local`-kansio (1) ja paina `Import`-kuvaketta (2). 

![Avaa-dialogi](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/AvaaIkkuna.png)

Valitse `cps`-tiedosto (1) ja paina `Avaa` (2).

## Jälikäsittelytiedoston käyttöönotto

Jälkikäsittelytiedostoa voidaan käyttää yhdessä geneeristen jyrsin- tai muiden koneiden kanssa. Jos käytössä oleva kone on jo luotu ohjelmaan, sitä ei tarvitse ottaa erikseen käyttöön, vaan se on osa koneen konfiguraatiota. Jälkikäsittelijän lisääminen työstökonekirjastossa olevaan koneeseen on kuvattu koneistusasetusten yhteydessä, ks. [ohje](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/wiki/Machine-Settings/_edit#koneasetusten-luominen-ja-muokkaaminen)

![Laitteen sisältämä jälkikäsittelijä](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/Jovalittu.png)

### Geneerinen työstökone
Geneeristä konetta käytettäessä jälkikäsittelytiedosto otetaan käyttöön seuraavasti:

![Actions-valikko](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/PostProcess.png)
. 

Valitaan `Actions`-ryhmästä (1) `Post process` (2). Jos näytöllä on tarpeeksi tilaa, toiminnon voi valita myös suoraan (3).

![Jälkikäsittelijän valinta](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/PostProcess2.png)


Avaa kirjaston valinta (1)

![Valintaikkuna](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/PostProcess3.png)

Valitse kirjastoksi `Local` (1) ja valitse oikea tiedosto (2). Jos sitä ei ole vielä asennettu, tuonnin voi käynnistää myös tässä vaiheessa (3).

> :warning: Jos käytät valmiiksi määriteltyä konetta `Machine library`-asetuksin, siellä on jo jälkikäsittelyn ohjaus. Älä valitse näissä tilanteissa enää toista jälkikäsittelijää!

> :warning: Fusion 360 muuttuu päivitysten myötä. Vanhemmissa versioissa näkyy erilainen ikkuna, kun jälkikäsittelytiedostoa otetaan käyttöön. Vanhemmissa versioissa valitaan kirjastoksi käyttäjän kirjasto (User Library).
