# Toimintasuunnitelma - Tehtävälista

## Osallistujat ja työnjako

**Max Vehman** - GitHub: Maguun  
**Tom Carlas** - GitHub: velmuelli-dev

Projektin pienen laajuuden vuoksi työ jakautui tasaisesti. Molemmat osallistuivat suunnitteluun, dokumentointiin ja testaukseen. Myös toimintasuunnitelman sisältö ja kehityskohteet käsiteltiin yhdessä.

## Palautteen analyysi

Projektin selkeyttä, toimivuutta ja testausta pidettiin onnistuneina. Kehitettävää löytyi tekoälyn käytön arvioinnista, yhteisen katselmoinnin dokumentoinnista ja tehtävien ajanhallinnasta.

Palautetta saatiin suhteellisen vähän, joten sen perusteella ei voida tehdä laajoja johtopäätöksiä käyttäjien tarpeista. Ehdotukset olivat kuitenkin perusteltuja ja toteutuskelpoisia.

Tärkeimmiksi kehityskohteiksi valittiin AI-työskentelyn arviointi ja katselmoinnin dokumentointi, koska ne parantavat ratkaisujen jäljitettävyyttä ja helpottavat virheiden havaitsemista. Kolmanneksi valittiin tehtävien määräajat, joita vertaispalautteissa ehdotettiin.

Tehtävien tallennusta ehdotettiin myös kehityskohteeksi. Nykyisessä sovelluksessa tallennus toimii selaimen localStorage-toiminnolla, mutta tiedot ovat sidottuja käytettävään selaimeen ja voivat kadota selaimen tietoja poistettaessa.

Laajemmassa sovelluksessa tallennus voitaisiin toteuttaa erillisellä tietokannalla. Samalla voitaisiin harkita työpöytä- tai mobiilisovellusta. Tämä mahdollistaisi tietojen hallinnan kehittämisen nykyistä ratkaisua pidemmälle. Muutos jätetään tässä vaiheessa toteuttamatta, koska se kasvattaisi projektin laajuutta merkittävästi.

## Toimenpiteet

### 1. AI-työskentelyn kehittäminen

Projektissa tekoälyä hyödynnettiin suunnittelussa, ohjelmoinnissa ja dokumentoinnissa. Sen tuottama sovellus testattiin onnistuneesti, mutta tekoälyn ehdotusten arviointi jäi pääasiassa lopputuloksen toimivuuden tarkistamiseen.

Jatkossa tekoälyn käyttöä kehitettäisiin vaiheittaisemmaksi. Koko toteutuksen pyytämisen sijaan työ jaettaisiin pienempiin kokonaisuuksiin. Jokaiselle vaiheelle määriteltäisiin vaatimukset, joiden perusteella ehdotettu ratkaisu arvioitaisiin ennen seuraavaan vaiheeseen siirtymistä.

Tekoälyn ehdotuksia vertailtaisiin tarvittaessa vaihtoehtoisiin toteutustapoihin koodin selkeyden, ylläpidettävyyden ja virhetilanteiden käsittelyn perusteella. Havaitut ongelmat kirjattaisiin ja niiden avulla tarkennettaisiin seuraavia tekoälylle annettavia ohjeita.

**Onnistumisen tarkistaminen:** Toteutetaan kokeiluna yksi uusi ominaisuus vaiheittain. Jokaisesta vaiheesta kirjataan tekoälyn ehdotus, oma arvio, mahdolliset korjaukset ja testitulos. Onnistuminen todetaan, kun vaatimus täyttyy ja tehdyt ratkaisut pystytään perustelemaan itsenäisesti.

### 2. Yhteisen katselmoinnin kehittäminen

Projektissa molemmat osallistuivat ratkaisujen tarkistamiseen, mutta katselmointien dokumentointia voisi kehittää.

Jatkossa muutokset tarkistettaisiin yhdessä ennen niiden hyväksymistä. GitHubiin kirjattaisiin, mitä muutettiin paremmin, kuka muutoksen tarkisti, mitä havaittiin ja tarvittiinko korjauksia.

**Onnistumisen tarkistaminen:** Valitaan yksi koodimuutos ja tehdään siitä katselmointi.

### 3. Tehtävien määräajat

Vertaispalautteissa ehdotettiin tehtävien ajanhallintaan liittyviä toimintoja. Nykyisessä sovelluksessa tehtäviä voi hallita, mutta niille ei voi asettaa määräpäivää.

Jatkokehityksessä lisättäisiin päivämääräkenttä, jonka avulla käyttäjä voi määrittää tehtävän määräajan. Määräpäivä näytettäisiin tehtävälistassa ja tallennettaisiin muiden tehtävätietojen mukana.

**Onnistumisen tarkistaminen:** Lisätään tehtävä määräpäivällä ja päivitetään sivu. Tarkistetaan, että määräpäivä näkyy oikein ja säilyy tallennettuna. 

## Johtopäätökset

Keskeisin kehityskohde on tekoälyn käytön muuttaminen järjestelmällisemmäksi. Vaiheittainen toteutus, vaihtoehtoisten ratkaisujen arviointi ja havaittujen virheiden hyödyntäminen parantaisivat ratkaisujen laatua ja ymmärrettävyyttä.

Yhteisen katselmoinnin dokumentointi tukisi tätä tekemällä tarkistusprosessista jäljitettävän.

Toiminnallisista kehityskohteista tärkeimmäksi valittiin tehtävien määräajat. Pidemmällä aikavälillä tietokantapohjainen tallennus mahdollistaisi sovelluksen laajemman kehittämisen.

## Tekoälyn käyttö

ChatGPT:tä käytettiin koko projektissa yleisenä tukena eri vaiheissa. Tässä toimintasuunnitelmassa sitä hyödynnettiin myös tekstin jäsentelyyn ja kieliasun tarkistamiseen.

Ratkaisut perustuvat saatuun palautteeseen ja omiin arvioihimme. Tekoälyn ehdotukset tarkistettiin, ja vastuu lopullisesta sisällöstä oli projektin tekijöillä.
