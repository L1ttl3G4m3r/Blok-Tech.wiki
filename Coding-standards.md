## Inhoudsopgave
- [Algemeen](#algemeen)
  - [Code Taal](#code-taal)
  - [Rollenverdeling](#rollenverdeling)
  - [Commit Berichten](#commit-berichten)
  - [Code Reviews](#code-reviews)
  - [Documentatie](#documentatie)
  - [Pull Requests](#pull-requests)
  - [Taakverdeling](#taakverdeling)
  - [Ziekte](#ziekte)
  - [Code Fixen](#code-fixen)
- [Frontend](#frontend)
  - [Bestandsstructuur](#bestandsstructuur)
  - [Afbeeldingen](#afbeeldingen)
  - [CSS Structuur](#css-structuur)
  - [Semantiek](#semantiek)
  - [Stylesheets](#stylesheets)
  - [Consistentie](#consistentie)
  - [EJS en CSS](#ejs-en-css)
  - [JavaScript Separatie](#javascript-separatie)
  - [Toegankelijkheid (Accessibility)](#toegankelijkheid-accessibility)
  - [Responsief Design](#responsief-design)
  - [Performance Optimalisatie](#performance-optimalisatie)
- [Backend](#backend)
  - [Server.js Logica](#serverjs-logica)
  - [Commentaar](#commentaar)
  - [Versiebeheer](#versiebeheer)
  - [Constanten](#constanten)
  - [Routing](#routing)
  - [Error Handling](#error-handling)
  - [Beveiliging](#beveiliging)
  - [Logging](#logging)
  - [Testen](#testen)
  - [Dependency Management](#dependency-management)
  - [Omgevingsvariabelen](#omgevingsvariabelen)

---

## Algemeen

### Code Taal
Alle code wordt in het Engels geschreven (ook de URL's), maar de inhoud van de website is in het Nederlands.

**Voorbeeld:**
```

// Goede praktijk
const getUser = async (req, res) => {
const user = await User.findById(req.params.id);
res.json(user);
};

```

### Rollenverdeling
Backenders komen niet aan de CSS en frontenders komen niet aan de `server.js`.

### Commit Berichten
Zorg ervoor dat commit berichten helder en beschrijvend zijn. Gebruik een uniforme stijl.

**Voorbeeld:**
```

feat: voeg functionaliteit X toe
fix: corrigeer bug in module Y

```

### Code Reviews
Implementeer verplichte code reviews voordat code wordt gemerged.

### Documentatie
Documenteer complexe code onderdelen en API's. Gebruik tools zoals JSDoc voor JavaScript om documentatie automatisch te genereren.

**Voorbeeld:**
```

/**

* Haalt een gebruiker op uit de database.
* @param {Object} req - Request object.
* @param {Object} res - Response object.
*/
const getUser = async (req, res) => {
const user = await User.findById(req.params.id);
res.json(user);
};

```

### Pull Requests
Pull requests mogen alleen gemerged worden naar de `dev` branch. Niemand werkt direct in `dev`.

### Taakverdeling
Iedereen krijgt zijn eigen taak om de voortgang te waarborgen. Dit wordt bijgehouden in onze wiki en om de week vernieuwd.

### Ziekte
Ziek zijn betekent niet dat taken niet af moeten. Indien nodig, wordt een vervanger aangewezen om de impact op het team te minimaliseren.

### Code Fixen
Werkt de code niet? Er wordt iemand aangewezen om dit zo snel mogelijk op te lossen.

---

## Frontend

### Bestandsstructuur
Normale pagina's staan in de `views` map, onderdelen van de pagina komen in de `views/partials` map.

**Voorbeeld:**
```

/views
index.ejs
about.ejs
/partials
header.ejs
footer.ejs

```

### Afbeeldingen
Lokale afbeeldingen worden geplaatst in mappen binnen de `static` map met een naam die aangeeft waar ze voor bedoeld zijn.

**Voorbeeld:**
```

/static
/images
logo.png
background.jpg

```

### CSS Structuur
In de CSS worden comments gebruikt voor betere overdraagbaarheid en structuur.

**Voorbeeld:**
```

/* Header styling */
.header {
background-color: \#333;
color: white;
}

```

### Semantiek
Gebruik zoveel mogelijk classes en ID's om de code semantisch correct te houden.

### Stylesheets
Alle stijlen moeten zoveel mogelijk in `style.css` staan. Alleen in overleg mag een extra CSS-bestand worden aangemaakt.

**Voorbeeld:**
```

<link rel="stylesheet" href="/css/style.css">

```

### Consistentie
Voor consistente en leesbare code wordt een npm-package gebruikt.

**Voorbeeld:**
```

{
"devDependencies": {
"prettier": "^2.7.1"
}
}

```

### EJS en CSS
Schrijf geen CSS in de EJS-bestanden.

**Slechte praktijk:**
```

<style>
.header { background-color: blue; }
</style>

```

**Goede praktijk:**
```

<link rel="stylesheet" href="/css/style.css">

```

### JavaScript Separatie
JavaScript staat apart van de EJS-bestanden, tenzij dit niet anders kan.

**Voorbeeld:**
```

<script src="/js/main.js"></script>

```

### Toegankelijkheid (Accessibility)
Houd rekening met de WCAG-richtlijnen (Web Content Accessibility Guidelines) om een toegankelijke website te maken. Zorg ervoor dat je website **waarneembaar**, **bedienbaar**, **begrijpelijk** en **robuust** is.

**Best practices:**
- Gebruik alternatieve tekst (alt-text) voor afbeeldingen zodat schermlezers de inhoud kunnen begrijpen.
- Zorg dat alle functies toegankelijk zijn via toetsenbordnavigatie.
- Gebruik een goed contrast tussen tekst en achtergrond voor leesbaarheid.
- Voeg ondertiteling of transcripties toe aan media zoals video's en podcasts.

**Voorbeeld:**
```

<img>
<button aria-label="Open menu">Menu</button>

```

### Responsief Design
Implementeer responsief design om de website optimaal te laten functioneren op verschillende apparaten en schermformaten.

**Best practices:**
- Gebruik CSS-media queries om stijlen aan te passen aan verschillende schermgroottes.
- Pas flexibele grids en lay-outs toe met percentages in plaats van vaste pixels.
- Gebruik moderne technieken zoals Flexbox en CSS Grid.

**Voorbeeld:**
```

/* Mobile-first aanpak */
@media (min-width: 768px) {
.container {
display: grid;
grid-template-columns: 1fr 1fr;
}
}

```

### Performance Optimalisatie
Optimaliseer de laadsnelheid van je website door gebruik te maken van Web Performance Optimization (WPO).

**Best practices:**
- Minimaliseer HTTP-verzoeken door bestanden samen te voegen.
- Gebruik lazy loading voor afbeeldingen en niet-essentiële content.
- Optimaliseer afbeeldingen door compressie en gebruik moderne formaten zoals WebP.

**Voorbeeld:**
```

<img>
```

**Voorbeeld van een geoptimaliseerde serverconfiguratie:**
```

const compression = require('compression');
app.use(compression()); // Zorgt voor kleinere bestanden bij verzending naar de browser

```

---

## Backend

### Server.js Logica
In `server.js` staat alles op volgorde van logica binnen de website.

**Voorbeeld:**
```

app.use(express.json());
app.get('/users', getUsers);
app.post('/users', createUser);

```

### Commentaar toevoegen aan code:
Code wordt voorzien van comments voor betere overdraagbaarheid.

**Voorbeeld:** 
```

// Haalt alle gebruikers op
app.get("/users", async(req,res)=>{...})

```

### Versiebeheer
Houd een strikt versiebeheer aan met behulp van semantische versiebeheer (SemVer). Gebruik de indeling `MAJOR.MINOR.PATCH`:
- **MAJOR**: Verhoog bij incompatibele wijzigingen.
- **MINOR**: Verhoog bij toevoegingen die achterwaarts compatibel zijn.
- **PATCH**: Verhoog bij achterwaarts compatibele bugfixes.

**Voorbeeld:**
```


# Nieuwe feature toevoegen

git checkout -b feature/new-feature
git commit -m "feat: implement new feature"
git push origin feature/new-feature

```

### Constanten
Gebruik constanten om herbruikbare waarden centraal te definiëren. Dit verhoogt de leesbaarheid en voorkomt fouten door hardcoded waarden.

**Voorbeeld:**
```

const PORT = process.env.PORT || 3000;
const API_BASE_URL = '/api/v1';

app.listen(PORT, () => console.log(`Server running on port ${PORT}`));

```

### Routing
Gebruik Express Router voor modulariteit en onderhoudbaarheid van routes.

**Voorbeeld:**
```

const express = require('express');
const router = express.Router();

router.get('/users', (req, res) => {
res.send('List of users');
});

router.post('/users', (req, res) => {
res.send('Create a user');
});

app.use('/api', router);

```

### Error Handling
Implementeer foutafhandeling met `try/catch` en gebruik middleware voor centrale foutafhandeling.

**Voorbeeld:**
```

app.use((err, req, res, next) => {
console.error(err.stack);
res.status(err.status || 500).json({ error: err.message });
});

// Custom error class
class ApiError extends Error {
constructor(statusCode, message) {
super(message);
this.statusCode = statusCode;
}
}

```

### Beveiliging
Gebruik beveiligingsmaatregelen zoals Helmet en invoervalidatie om kwetsbaarheden te voorkomen.

**Voorbeeld:**
```

const helmet = require('helmet');
app.use(helmet());

```

### Logging
Gebruik een logging library zoals Winston voor consistente foutregistratie.

**Voorbeeld:**
```

const winston = require('winston');

const logger = winston.createLogger({
level: 'info',
format: winston.format.json(),
transports: [
new winston.transports.Console(),
new winston.transports.File({ filename: 'error.log', level: 'error' })
]
});

logger.info('Application started');

```

### Testen
Schrijf tests met een framework zoals Jest om functionaliteit te valideren.

**Voorbeeld (Jest):**
```

test('should add two numbers', () => {
expect(1 + 2).toBe(3);
});

```

### Dependency Management
Gebruik een package manager zoals npm of Yarn om dependencies te beheren en versies vast te leggen.

**Voorbeeld (package.json):**
```

{
"dependencies": {
"express": "^4.17.1"
},
"devDependencies": {
"jest": "^27.0.0"
}
}

```

### Omgevingsvariabelen
Gebruik een `.env` bestand voor configuratieparameters die variëren tussen omgevingen.

**Voorbeeld (.env):**
```

PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASS=password123

```

**In code gebruiken:**
```

require('dotenv').config();

const PORT = process.env.PORT;
console.log(`Server running on port ${PORT}`);

```