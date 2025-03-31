# Coding standaarden

## Inhoudsopgave
- [[Algemeen](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#algemeen)](#algemeen)
  - [[Code taal](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#code-taal)](#code-taal)
  - [[Rollenverdeling](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#rollenverdeling)](#rollenverdeling)
  - [[Pull requests](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#pull-requests)](#pull-requests)
  - [[Taakverdeling](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#taakverdeling)](#taakverdeling)
  - [[Ziekte](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#ziekte)](#ziekte)
  - [[Code fixen](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#code-fixen)](#code-fixen)
- [[Frontend](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#frontend)](#frontend)
  - [[Bestandsstructuur](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#bestandsstructuur)](#bestandsstructuur)
  - [[Afbeeldingen](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#afbeeldingen)](#afbeeldingen)
  - [[CSS structuur](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#css-structuur)](#css-structuur)
  - [[Semantiek](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#semantiek)](#semantiek)
  - [[Stylesheets](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#stylesheets)](#stylesheets)
  - [[Consistentie](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#consistentie)](#consistentie)
  - [[EJS en CSS](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#ejs-en-css)](#ejs-en-css)
  - [[JavaScript separatie](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#javascript-separatie)](#javascript-separatie)
- [[Backend](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#backend)](#backend)
  - [[Server.js logica](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#serverjs-logica)](#serverjs-logica)
  - [[Commentaar](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#commentaar)](#commentaar)
  - [[Versiebeheer](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#versiebeheer)](#versiebeheer)
  - [[Constanten](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#constanten)](#constanten)
  - [[Routing](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#routing)](#routing)
  - [[Error handling](https://chatgpt.com/c/67ea9474-ad1c-8004-bec1-fdf552534f58#error-handling)](#error-handling)

## Algemeen

### Code taal
Alle code wordt in het Engels geschreven (ook de URL's), maar de inhoud van de website is in het Nederlands.

**Voorbeeld:**
```javascript
// Goede praktijk
const getUser = async (req, res) => {
  const user = await User.findById(req.params.id);
  res.json(user);
};
```

### Rollenverdeling
Backenders komen niet aan de CSS en frontenders komen niet aan de `server.js`.

### Pull requests
Pull requests mogen alleen gemerged worden naar de `dev` branch. Niemand werkt direct in `dev`.

### Taakverdeling
Iedereen krijgt zijn eigen taak om de voortgang te waarborgen. Dit wordt bijgehouden in onze wiki en om de week vernieuwd.

### Ziekte
Ziek zijn betekent niet dat taken niet af moeten. Indien nodig, wordt een vervanger aangewezen om de impact op het team te minimaliseren.

### Code fixen
Werkt de code niet? Er wordt iemand aangewezen om dit zo snel mogelijk op te lossen.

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
  /icons
    search.svg
    menu.svg
```

### CSS structuur
In de CSS worden comments gebruikt voor betere overdraagbaarheid en structuur.

**Voorbeeld:**
```css
/* Header styling */
.header {
  background-color: #333;
  color: white;
}
```

### Semantiek
Gebruik zoveel mogelijk classes en ID's om de code semantisch correct te houden.

### Stylesheets
Alle stijlen moeten zoveel mogelijk in `style.css` staan. Alleen in overleg mag een extra CSS-bestand worden aangemaakt.

### Consistentie
Voor consistente en leesbare code wordt een npm-package gebruikt.

**Voorbeeld:**
```json
{
  "devDependencies": {
    "prettier": "^2.7.1"
  }
}
```

### EJS en CSS
Schrijf geen CSS in de EJS-bestanden.

**Slechte praktijk:**
```html
<style>
  .header { background-color: blue; }
</style>
```

**Goede praktijk:**
```html
<link rel="stylesheet" href="/css/style.css">
```

### JavaScript separatie
JavaScript staat apart van de EJS-bestanden, tenzij dit niet anders kan.

**Voorbeeld:**
```html
<!-- Goede praktijk -->
<script src="/js/main.js"></script>
```

## Backend

### Server.js logica
In `server.js` staat alles op volgorde van logica binnen de website.

### Commentaar
Code wordt voorzien van comments voor betere overdraagbaarheid.

**Voorbeeld:**
```javascript
// Haalt alle gebruikers op
the app.get('/users', async (req, res) => {
  const users = await User.find();
  res.json(users);
});
```

### Versiebeheer
Gebruik altijd de nieuwste codeversie en spreek elkaar hierop aan als dit niet gebeurt.

### Constanten
Gebruik constanten voor het aanroepen van onderdelen in de code.

**Voorbeeld:**
```javascript
const PORT = 3000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

### Routing
De routing is in het Engels en heeft een duidelijke eigen route. Is dit niet het geval? Dan moet de code worden samengevoegd onder een bestaande route.

**Voorbeeld:**
```javascript
app.get('/users', getUsers);
app.get('/users/:id', getUserById);
```

### Error handling
Gebruik altijd error handling (`try/catch`) om fouten op te vangen en correct af te handelen.

**Voorbeeld:**
```javascript
try {
  const data = await fetchData();
} catch (error) {
  console.error('Error fetching data', error);
}
```