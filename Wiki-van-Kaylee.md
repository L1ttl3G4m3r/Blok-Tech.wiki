Welkom bij de Wiki pagina van Kaylee. Hierin schrijf ik mijn vooruitgangen en iteraties. Bij vragen of onduidelijkheden hoor ik het graag.

Veel annotaties zijn gemaakt in Goodnotes. Hier de link: <a href scr="https://share.goodnotes.com/s/v0IIwUKun51bNXIygKV1sJ">Goodnotes</a>
Werkt deze link niet? Geen zorgen, aan het eind van het blok geef ik een link naar het complete pdf bestand.

## Week 1
In week 1 heb ik mij aangesloten bij de lessen die voornamelijk gingen over herhaling van JavaScript en desbetreffende kennis die je na deze week zou moeten beheersen. Zo kreeg ik de opdracht om opdrachten hierbij te maken en deze heb ik uitegewerkt in Scrimba. Hierbij dan ook de link naar mijn Scrimba account met mijn scrims hierin: <a href src="https://scrimba.com/@L1ttl3G4m3r:scrims">Scrimba account</a>

Hier ben ik dan ook thuis mee verder aan de slag gegaan, omdat er in de les geen tijd meer voor was.


Na de basis uitleg ben ik verder informatie gaan verschaffen over API's en hoe en wat een json bestand is. Hier heb ik geen aantekeningen van hoeven te maken.

## Week 2
Over week 2 heb ik een aantal aantekeningen gemaakt te vinden in bovenstaande link naar Goodnotes. Verder ben ik aan de slag gegaan met de eerste opzet voor de webserver en de eerste documenten voor het gezamenlijke project. Hier heb ik een soort template van gemaakt dat als ik samen ga werken in het team wij gemakkelijk dingen kunnen aanpassen. Hierbij heb ik ook meteen gecheckt of het uiteindelijk natuurlijk werkt, anders hebben we er uiteindelijk alsnog niks aan.

In deze week heb ik ook nagedacht over welke kant van coderen ik nou liever zou willen doen en toen ben ik gekomen op Backend. Ik wilde hier sowieso nog meer in leren en als ik deze vaardigheid en kennis kan vergroten door in dit project deze functie te kiezen help ik mijzelf er alleen maar mee.

## Week 3
In week 3 zijn we begonnen met het maken van groepen en zijn we dan ook meteen begonnen met onze eerste idee generatie. Deze ideeën staan duidelijk uitgelegd in onze read.me. Dit omdat wij dit gezamenlijk hebben besproken en bedacht. Deze informatie vind je onder het kopje Documentatie.

Vervolgens kregen wij de opdracht om 5 job stories te schrijven t.b.v. de gebruiker om zo gezamenlijk tot een list of requirements te kunnen komen. Bij deze de 5 job stories waar ik op ben gekomen:
* **Levens inspiratie**:
Wanneer ik een tattoo overweeg, wil ik op basis van mijn levensfase suggesties krijgen, zodat mijn tattoo niet alleen bij mijn smaak, maar ook bij mijn persoonlijke groei past.
* **Onconventionele tattoo-plaatsing**:
Wanneer ik een unieke tattoo wil, wil ik suggesties krijgen voor minder gebruikelijke lichaamsplekken en hoe die het ontwerp beïnvloeden, zodat ik een opvallende en persoonlijke keuze kan maken.
* **Geschikte artiest vinden**:
Wanneer ik een tattoo ontwerp heb dat ik mooi vind, wil ik kunnen zien welke tattoo-artiesten gespecialiseerd zijn in deze stijl, zodat ik de juiste persoon kan kiezen om mijn idee tot leven te brengen.
* **Betekenisvolle tattoo ontwerpen**:
Wanneer ik een tattoo wil laten zetten met een persoonlijke betekenis, wil ik geholpen worden met het vertalen van mijn verhaal naar een passend ontwerp, zodat mijn tattoo echt iets voor mij betekent.
* **Twijfels wegnemen**:
Wanneer ik moeite heb met het kiezen van een tattoo, wil ik verschillende stijlen en ideeën kunnen vergelijken, zodat ik zeker weet dat mijn keuze bij mij past en ik hier geen spijt van krijg.

Bij de tweede les van deze week begreep ik helemaal niks meer van wat ik eerder had gecodeerd. Ik ben daarom opnieuw begonnen en toen ik dat deed werkte het live zetten van de webserver weer. Zo heb ik ook een eerste invulformulier gemaakt en zal ik later ook een pagina gaan toevoegen voor als het formulier ingevuld is.

Ik heb 3 lo-fi wireframes gemaakt in Figma die ik vrijdag ga voorstellen om te kijken of dit goed is of dat er nog dingen aangepast moeten worden.
![Figma wireframes](https://github.com/user-attachments/assets/456627d7-907b-4c14-9b0b-7e4813d4fe52)

### Feedback
Deze feedback ronde had ik geen vragen nog. Wellicht komen die volgende week als ik wat meer nog hebben coderen en het lukt niet. Vaak vraag ik deze dingen al namelijk in de les dus dan hoef ik die niet tijdens de feedback te vragen.

## Week 4
Na de feedback zijn we in call gegaan om wat taken te verdelen. Mijn taak is geworden dat ik de GitHub bijhoud en voor nu dat ik de klaar.ejs bestand aanmaak zodat we volgende week hier meteen mee aan de slag mee kunnen als Christian de Database heeft opgezet. Dit is gelukt. De code heb ik gepushed naar de development branch.
![image](https://github.com/user-attachments/assets/f3f55981-5b24-4d76-9590-77a3206d02d1)

Tijdens de eerste les van week 4 hebben Tess en ik de coding standards aangemaakt en aangepast. Deze heb ik naar het Nederlands vertaald zodat dit overeen komt met alle andere onderdelen binnen onze repository.

In de les hebben we taken besproken. Mijn taak is om onderzoek te doen naar API's en welke wij waar in de code gaan gebruiken zodat dit overzichtelijker wordt voor ons als team. Bij deze het onderdeel over API's:

### Onderzoek API's

#### 1. **ListJS**

- **Functie**: Sorteer en filter systeem voor interactieve lijsten.
- **Integratie**: Gebruik in frontend met JavaScript om interactieve lijsten te maken.


#### 2. **Pinterest API**

- **Functie**: Data voor tattoo-ideeën.
- **Integratie**:
    - Installeer `pinterest-node-api` met npm.
    - Gebruik OAuth 2.0 voor authenticatie.
    - Haal data op van Pinterest met behulp van API-methoden.


#### 3. **Artisan Tattoo Assistant API**

- **Functie**: Lijst van artiesten en shops.
- **Integratie**:
    - Clone de repository van GitHub.
    - Installeer vereiste dependencies (Node.js, PostgreSQL of SQLite).
    - Gebruik de API om artiesten en shops op te halen.


#### 4. **Augmented Reality (AR) API**

- **Functie**: Preview van tattoo op lichaam.
- **Integratie**:
    - Gebruik een AR-bibliotheek zoals AR.js of A-Frame.
    - Integreer in frontend om AR-functionaliteit te bieden.


#### Voorbeeld van AR.js Integratie

```javascript
// Voorbeeld van AR.js integratie
const arjs = require('ar-js');

// Maak een AR-scène
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(70, window.innerWidth / window.innerHeight, 0.01, 20);
const renderer = new THREE.WebGLRenderer({
  canvas: document.getElementById('canvas'),
  antialias: true
});

// Voeg AR-functionaliteit toe
const arButton = ARJS.Button.createButton(renderer, {
  // Parameters
});

// Voeg tattoo-model toe aan de AR-scène
const tattooModel = new THREE.Mesh(new THREE.SphereGeometry(0.5, 32, 32), new THREE.MeshBasicMaterial({ color: 0xffffff }));
scene.add(tattooModel);

// Update de AR-scène
function animate() {
  requestAnimationFrame(animate);
  renderer.render(scene, camera);
}
animate();
```


#### Voorbeeld van Pinterest API Integratie

```javascript
// Voorbeeld van Pinterest API integratie
const PinterestAPI = require('pinterest-node-api');
const pinterest = new PinterestAPI({
  app_id: 'YOUR_APP_ID',
  app_secret: 'YOUR_APP_SECRET'
});

// Haal boards op
pinterest.boards.getBoards({
  fields: 'id,name'
}, (err, response) => {
  if (err) {
    console.error(err);
  } else {
    console.log(response);
  }
});
```


#### Voorbeeld van Artisan Tattoo Assistant API Integratie

```javascript
// Voorbeeld van Artisan Tattoo Assistant API integratie
const axios = require('axios');

// Haal artiesten op
axios.get('http://localhost:8080/artists')
  .then(response => {
    console.log(response.data);
  })
  .catch(error => {
    console.error(error);
  });
```


### Overzicht Schema

| API Naam | Functie | Integratie |
| :-- | :-- | :-- |
| **ListJS** | Sorteer en filter systeem | Gebruik in frontend voor interactieve lijsten |
| **Pinterest API** | Data voor tattoo-ideeën | Gebruik `pinterest-node-api` voor toegang tot Pinterest data |
| **Artisan Tattoo Assistant API** | Lijst van artiesten en shops | Gebruik de API van GitHub voor artiesten en shops |
| **Augmented Reality (AR) API** | Preview van tattoo op lichaam | Gebruik een AR-bibliotheek zoals AR.js of A-Frame |

In de tweede les hebben we uitleg gekregen over hashing, validators en xss. Dit heb ik meteen toegevoegd aan onze code zodat deze beter beschermd is. Ook heb ik Christian geholpen met het uitleggen van het maken van een login pagina.

![image](https://github.com/user-attachments/assets/e3fe9a99-1ed7-47f3-bbd3-237f61b70706)
![image](https://github.com/user-attachments/assets/fa548e37-2e6d-4082-81d1-509a1eb6420d)

Hierna wilde ik toch wat dieper duiden in de API's en of er niet betere opties zijn. Hier komt de volgende informatie vandaan:

### API research

1. **Pinterest API:** De API kan worden gebruikt om pins en borden op te halen, echter vereist dit wel goedkeuring van Pinterest en dat maakt het mogelijk beperkt.

2. **Alternatieve API's:** Voor meer flexibiliteit heb ik de volgende API's gevonden:
* Getty Images API: Biedt een grote collectie stockfoto's, waaronder tattoo-afbeeldingen.
* Unsplash API: Gratis te gebruiken en biedt een breed scala aan afbeeldingen, inclusieg tattoo's.


Hieruit is wel gekomen dat Pinterest niet de meest fijne manier is om deze data op te halen. Daarom heb ik ervoor gekozen om dit aan te passen naar Unsplash API.

Mijn volgende vraag gaat over **Artisan Tattoo Assistant API**. Wat kan dit en is het echt geschikt voor ons? Dit heb ik gevonden:

De database gaat over het opvragen van shops, artiesten, customers en appointments. Nou willen wij customers niet gaan gebruiken dus die zullen we eruit laten, maar deze api zou wel fijn kunnen werken met onze andere API van Unsplash.


Deze zelfde vraag heb ik over **Augmented Reality (AR) API** en zijn werking hiervan:

We kunnen ARKit of ARCore gebruiken om oppervlaktes te detecteren en hier objecten op te plakken, maar de database van eventuele afbeeldingen kunnen wij niet zomaar vanuit een plaatje zomaar koppelen vanwege background etc. Dit zal dus ook een optie worden die wij als laatste gaan uitproberen en testen. Wel kunnen we dan denken aan de volgende onderdelen:

1. Huiddetectie: Door het gebruik van computervision-algoritmen kan de huid gedetecteerd worden en daarop een plaatje geplaatst worden.
2. Tattoo-overlay: Het plaatsen van virtuele tattoo-ontwerpen op de huis en deze realtime aan kunnen passen.
3. Aanpassing: Hiermee zorg je dat de gebruiker de grootte, positie en rotatie kan aanpassen van de virtuele tattoo.
4. Realistische weergave: Hiermee implementeer je geavanceerde renderingtechnieken om de virtuele tattoo er natuurlijk uit te laten zien.


### Feedback

**Vragen die ik zelf heb:**
* Hoe combineer je API's op een makkelijke manier. We hebben nu een api met artiesten en shops etc. Hoe koppel je deze aan bijvoorbeeld unsplash api waarbij je allemaal plaatjes hebt van tattoo's.
* Hoe kan je op een makkelijke manier tags koppelen aan foto's? Er is geen API voor.

**Antwoord:**
* Het eerste onderdeel over de API's combineren is niet echt realistisch en niet handig. Wat een betere optie is is om twee verschillende gebruikers te laten maken dat Artiesten zelf kunnen kiezen welke tattoo's zij kunnen maken om zo hun eigen portfolio aan te maken, waar gebruikers dan op kunnen vinden.
* Tags koppelen is wat moeilijk. De docent geeft aan dat het misschien een betere optie is om een "achter de hand" data collectie te hebben waar alle tags instaan. Eventueel (zat ik zelf aan te denken) kan je bij het maken van een eigen collectie dat mensen dit zelf kunnen toevoegen i.p.v. dat wij alle afbeeldingen toevoegen. Zo maken we meer een community waar elke gebruiker kan bijdragen aan een betere app/website.

## Week 5
Na de feedback ben ik meteen aan de slag gegaan met het kijken naar de ios API voor het aan kunnen spreken van de camera en fotobibliotheek. Echter na wat onderzoek ben ik erachter gekomen dat er helemaal geen API voor nodig is. De benodigde code heb ik toegevoegd en werkt voor in ieder geval de website.

![image](https://github.com/user-attachments/assets/1fd7d40a-8773-40de-8911-8b3150ae42c9)


Nu wilde ik ook checken of het echt op ios werkt dus ben ik gaan uitzoeken hoe ik mijn localhost kan delen over wifi naar mijn telefoon. De volgende code heb ik alleen toe hoeven voegen en ook toen ik keek op mijn telefoon werkte de knop.

![image](https://github.com/user-attachments/assets/0b2b9348-0865-4c1d-913c-5bffa21b162d)
<img src="https://github.com/user-attachments/assets/2058899e-b7f9-4193-bd80-2d53d2dd93d5"  width=20%>
