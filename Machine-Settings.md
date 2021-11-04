# Koneistusasetukset
Ennen koneistuksen aloittamista tehdään koneen asetukset. Seuraavassa kuvassa on Exitech E2-1325 jyrsinkoneen asetusikkuna, joka avautuu valitsemalla `Manage`-ryhmästä `Machine Library`.

![konekirjasto](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/Machine1.png)

Käyttäjän luomat koneasetukset löytyvät `Local`-kirjastosta (1). Käytössä oleva kone valitaan luetteloikkunasta (2). Koneeseen liittyviä asetuksia luodaan, viedään, tuodaan, muokataan tai poistetaan painikevalikon (3) avulla. Ainoastaan `Local`-kirjaston koneita voi muokata. Koneen perustiedot näkyvät `Info`-ruudussa (4).

## Koneasetusten luominen ja muokkaaminen

Uuden koneen lisääminen `Local`-kirjastoon on helpointa luomalla olemassa olevasta `Fusion 360`-kirjaston geneerisestä konetiedostosta kopio `Export`- tai `Copy`-toiminnolla. FabLab:n jyrsin on 3-akselinen ja sitä vastaava geneerinen malli on `Autodesk Generic 3 axis`.

### Jälkikäsittelijän valinta
Jotta kone toimisi oikein, sen tiedot on syötettävä geneerisen koneen tietojen tilalle. Lisäksi tarvitaan jälkikäsittelytiedosto `post processor` (1), jotta ohjelma kykenee tuottamaan jyrsinvalmistajan ohjelmiston kanssa yhteensopivaa G-koodia. 

![Jälkikäsittelijän lisääminen](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/Postbutton.png)

Avautuvasta dialogi-ikkunasta valitaan paikallisessa koneessa (1) oleva `FabLabCNC.cps`-tiedosto (2) ja painetaan `Select`-painiketta:

![Valinta](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/PostSelect.png)

Jälkikäsittelijän tiedoston asentaminen on kuvattu [tarkemmin täällä](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/wiki/CAM-Postprocessing#j%C3%A4lkik%C3%A4sittelytiedoston-lis%C3%A4%C3%A4minen).

Kun jälkikäsittelytiedosto on liitetty koneeseen, sitä ei enää tarvitse erikseen valita jyrsinratojen simuloinnin jälkeen. Riittää, kun valitsee `Setup`-dialogissa oikean koneen (1):

![Setup-dialogi](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/SetUp.png)

### Yleistiedot koneesta

Koneen yleistiedoissa kerrotaan koneen valmistaja ja mallitiedot sekä ohjaussovelluksen tiedot.

![Yleistiedot koneesta](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/Description.png)

### Ulottuvuuksien ja liikeratojen asetukset
Koneasetusten ehkä tärkein tehtävä on ohjata työkaluratojen luontia ja simulaatioita. Kun tiedot on syötetty, ohjelma osaa varoittaa laitteen mitat tai kapasiteetin ylittävistä malleista tai asetuksista. Osa koneen tiedoista on yleisluontoisia, eikä niitä käytetä varsinaisten liikeratojen luomiseen. Kappaleen kokoa, jyrsimen kierrosnopeutta tai akseleiden moottoreiden nopeuksia koskevat asetukset sen sijaan vaikuttavat työkaluratojen muodostamiseen.

#### Ulkomitat
`Dimensions`-sivun mitat eli ns. `Envelope`-asetukset kertovat koneen työstöalueen ulkomitat. Nämä ovat yleisluontoisia tietoja, joita ei käytetä työkaluratojen laskennassa ja simulaatioissa.

![Ulkomitat](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/Envelope2.png)

### Koneen toiminnot
Koneen toiminnoissa kerrotaan, mitä koneistuksen perustoimintoja laitteella voidaan tehdä. 

![Koneen toiminnot](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/Capabilities.png)

### Työkappaleen mitat
Yksi tärkeimmistä työkaluratojen suunnitteluun vaikuttavista tiedoista on työstettävän kappaleen enimmäismitat.

![Työstökappaleen mitat](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/Kappale2.png)

> :warning: Työstettävän kappaleen koordinaatit viittaavat Fusion 360:n koordinaattijärjestelmään, eivät koneen käyttämään koordinaatistoon. Kun määrittelet koneistusasetukset, muista muuttaa ohjelma käyttämään koneen koordinaatteja!

![Ohjelman ja koneen koordinaatit](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/Eri%20koordinaatit.png)

Fusion 360:ssa suunnitellun kappaleen koordinaatiston akseleiden suunnat (1) ja työstökoneen koordinaatiston akselit (2) eivät ole yhteneviä. Kone-kirjaston `Info`-ruudussa nämä näkyvät taas hieman eri tavalla: 

![Mitat konetiedoista katsottuna](https://github.com/Raision-seudun-koulutuskuntayhtyma/Fusion360Ohjeita/blob/main/docs/pics/K%C3%A4ytt%C3%B6liittym%C3%A4nMittatiedot2.png)

Koneen mitat (1) ja työstökappaleen mitat (2)

### Liikeparametrit