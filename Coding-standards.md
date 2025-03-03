# Coding standaarden

## Inhoudsopgave

1. [Variabelen](#variabelen)
2. [Functies](#functies)
3. [Objecten en data structuren](#objecten-en-data-structuren)
4. [Classes](#classes)
5. [SOLID](#solid)
6. [Testen](#testen)
7. [Munteenheid](#munteenheid)
8. [Error handelingen](#error-handelingen)
9. [Commentaar](#commentaar)

## **Variabelen**

### Gebruik betekenisvolle en goeie spelling met variabele namen

**Slecht:**

```javascript
const yyyymmdstr = moment().format("YYYY/MM/DD");
```

**Goed:**

```javascript
const currentDate = moment().format("YYYY/MM/DD");
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Gebruik dezelde vocabulaire voor de zelfde type variabel

**Slecht:**

```javascript
getUserInfo();
getClientData();
getCustomerRecord();
```

**Goed:**

```javascript
getUser();
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Gebruik zoekbare namen

We zullen meer code lezen dan we ooit zullen schrijven. Het is belangrijk dat de code die we
schrijven leesbaar en doorzoekbaar is. Door variabelen die uiteindelijk
betekenisvol zijn voor het begrijpen van ons programma _geen_ naam te geven, schaden we onze lezers.
Maak je namen doorzoekbaar. Hulpmiddelen zoals
[buddy.js](https://github.com/danielstjules/buddy.js) en
[ESLint](https://github.com/eslint/eslint/blob/660e0918933e6e7fede26bc675a0763a6b357c94/docs/rules/no-magic-numbers.md)
kunnen helpen bij het identificeren van naamloze constanten.

**Slecht:**

```javascript
// What the heck is 86400000 for?
setTimeout(blastOff, 86400000);
```

**Goed:**

```javascript
// Declare them as capitalized named constants.
const MILLISECONDS_PER_DAY = 60 * 60 * 24 * 1000; //86400000;

setTimeout(blastOff, MILLISECONDS_PER_DAY);
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Gebruik verklaarbare variabelen

**Slecht:**

```javascript
const address = "One Infinite Loop, Cupertino 95014";
const cityZipCodeRegex = /^[^,\\]+[,\\\s]+(.+?)\s*(\d{5})?$/;
const [_, city, zipCode] = address.match(cityZipCodeRegex) || [];
saveCityZipCode(city, zipCode);
```

**Goed:**

```javascript
const address = "One Infinite Loop, Cupertino 95014";
const cityZipCodeRegex = /^[^,\\]+[,\\\s]+(.+?)\s*(\d{5})?$/;
saveCityZipCode(
  address.match(cityZipCodeRegex)[1],
  address.match(cityZipCodeRegex)[2]
);
```

**[⬆ terug naar boven](#inhoudseopgave)**

### Vermijd mentale mapping

Expliciet is beter dan impliciet.

**Slecht:**

```javascript
const locations = ["Austin", "New York", "San Francisco"];
locations.forEach(l => {
  doStuff();
  doSomeOtherStuff();
  // ...
  // ...
  // ...
  // Wait, what is `l` for again?
  dispatch(l);
});
```

**Goed:**

```javascript
const locations = ["Austin", "New York", "San Francisco"];
locations.forEach(location => {
  doStuff();
  doSomeOtherStuff();
  // ...
  // ...
  // ...
  dispatch(location);
});
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Voeg geen onnodige context toe

Als je class/object naam jouw iets verteld, herhaal dat niet in je variabele namen.

**Slecht:**

```javascript
const Car = {
  carMake: "Honda",
  carModel: "Accord",
  carColor: "Blue"
};

function paintCar(car, color) {
  car.carColor = color;
}
```

**Goed:**

```javascript
const Car = {
  make: "Honda",
  model: "Accord",
  color: "Blue"
};

function paintCar(car, color) {
  car.color = color;
}
```

**[⬆ Terug naar boven](#inhoudsopgave)**

### Gebruik standaard parameters i.p.v. een "short circuiting" of "conditionals"

Standaardparameters zijn vaak schoner dan "short circuiting". Houd er rekening mee dat als u ze gebruikt, uw functie alleen standaardwaarden voor `undefined`-argumenten zal bieden. Andere "falsy"-waarden zoals `''`, `""`, `false`, `null`, `0` en
`NaN` worden niet vervangen door een standaardwaarde.

**Slecht:**

```javascript
function createMicrobrewery(name = "Hipster Brew Co.") {
  // ...
}
```

**Goed:**

```javascript
function createMicrobrewery(name) {
  const breweryName = name || "Hipster Brew Co.";
  // ...
}
```

**[⬆ terug naar boven](#inhoudsopgave)**

## **Functies**

### Argumentele functies (2 of minder ideaal)

Het beperken van het aantal functieparameters is ongelooflijk belangrijk omdat het
het testen van uw functie gemakkelijker maakt. Meer dan drie leidt tot een
combinatorische explosie waarbij u tonnen verschillende gevallen moet testen met
elk afzonderlijk argument.

Eén of twee argumenten is het ideale geval, en drie moet je indien mogelijk vermijden.
Alles wat meer is, moet worden geconsolideerd. Als je
meer dan twee argumenten hebt, probeert je functie meestal te veel te doen. In gevallen
waar dat niet het geval is, is een object op een hoger niveau meestal voldoende als
argument.

Omdat JavaScript het mogelijk maakt om objecten on-the-fly te maken, zonder veel class
boilerplate, kun je een object gebruiken als je merkt dat je veel argumenten nodig hebt.

Om duidelijk te maken welke eigenschappen de functie verwacht, kunt u de ES2015/ES6
destructureringssyntaxis gebruiken. Dit heeft een paar voordelen:

1. Wanneer iemand naar de functiehandtekening kijkt, is het meteen duidelijk welke eigenschappen worden gebruikt.
2. Het kan worden gebruikt om benoemde parameters te simuleren.
3. Destructurering kloont ook de opgegeven primitieve waarden van het argument object dat aan de functie is doorgegeven. Dit kan helpen bijwerkingen te voorkomen. Opmerking: objecten en arrays die worden gedestructureerd van het argument object worden NIET gekloond.
4. Linters kunnen u waarschuwen voor ongebruikte eigenschappen, wat onmogelijk zou zijn zonder destructurering.

**Slecht:**

```javascript
function createMenu(title, body, buttonText, cancellable) {
  // ...
}

createMenu("Foo", "Bar", "Baz", true);

```

**Goed:**

```javascript
function createMenu({ title, body, buttonText, cancellable }) {
  // ...
}

createMenu({
  title: "Foo",
  body: "Bar",
  buttonText: "Baz",
  cancellable: true
});
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Functies moeten maar een ding doen

Dit is veruit de belangrijkste regel in software engineering. Wanneer functies
meer dan één ding doen, zijn ze moeilijker te componeren, testen en te beredeneren.
Wanneer u een functie kunt isoleren tot slechts één actie, kan deze
gemakkelijk worden gerefactoriseerd en zal uw code veel schoner worden gelezen. Als u niets anders uit
deze gids meeneemt dan dit, zult u veel ontwikkelaars voor zijn.

**Slecht:**

```javascript
function emailClients(clients) {
  clients.forEach(client => {
    const clientRecord = database.lookup(client);
    if (clientRecord.isActive()) {
      email(client);
    }
  });
}
```

**Goed:**

```javascript
function emailActiveClients(clients) {
  clients.filter(isActiveClient).forEach(email);
}

function isActiveClient(client) {
  const clientRecord = database.lookup(client);
  return clientRecord.isActive();
}
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Namen van functies moeten zeggen wat ze doen

**Slecht:**

```javascript
function addToDate(date, month) {
  // ...
}

const date = new Date();

// It's hard to tell from the function name what is added
addToDate(date, 1);
```

**Goed:**

```javascript
function addMonthToDate(month, date) {
  // ...
}

const date = new Date();
addMonthToDate(1, date);
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Functies zouden een level van abstratie mogen bevatten

Als je meer dan één abstractieniveau hebt, doet je functie meestal
te veel. Het opsplitsen van functies leidt tot herbruikbaarheid en gemakkelijker
testen.

**Slecht:**

```javascript
function parseBetterJSAlternative(code) {
  const REGEXES = [
    // ...
  ];

  const statements = code.split(" ");
  const tokens = [];
  REGEXES.forEach(REGEX => {
    statements.forEach(statement => {
      // ...
    });
  });

  const ast = [];
  tokens.forEach(token => {
    // lex...
  });

  ast.forEach(node => {
    // parse...
  });
}
```

**Goed:**

```javascript
function parseBetterJSAlternative(code) {
  const tokens = tokenize(code);
  const syntaxTree = parse(tokens);
  syntaxTree.forEach(node => {
    // parse...
  });
}

function tokenize(code) {
  const REGEXES = [
    // ...
  ];

  const statements = code.split(" ");
  const tokens = [];
  REGEXES.forEach(REGEX => {
    statements.forEach(statement => {
      tokens.push(/* ... */);
    });
  });

  return tokens;
}

function parse(tokens) {
  const syntaxTree = [];
  tokens.forEach(token => {
    syntaxTree.push(/* ... */);
  });

  return syntaxTree;
}
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Verwijder dubbele code

Doe je uiterste best om dubbele code te vermijden. Dubbele code is slecht omdat het
betekent dat er meer dan één plek is om iets te veranderen als je
wat logica moet veranderen.

Stel je voor dat je een restaurant runt en je houdt je inventaris bij: al je
tomaten, uien, knoflook, kruiden, etc. Als je meerdere lijsten hebt waarop je dit bijhoudt, dan moeten ze allemaal worden bijgewerkt wanneer je een gerecht serveert met
tomaten erin. Als je maar één lijst hebt, is er maar één plek om bij te werken!

Vaak heb je dubbele code omdat je twee of meer licht
verschillende dingen hebt, die veel gemeen hebben, maar hun verschillen dwingen je
om twee of meer afzonderlijke functies te hebben die veel van dezelfde dingen doen. Het verwijderen
van dubbele code betekent het creëren van een abstractie die deze set van verschillende dingen kan verwerken met slechts één functie/module/klasse.

Het is cruciaal om de abstractie goed te krijgen, daarom moet u de
SOLID-principes volgen die in de sectie _Classes_ zijn uiteengezet. Slechte abstracties kunnen
erger zijn dan dubbele code, dus wees voorzichtig! Dit gezegd hebbende, als u
een goede abstractie kunt maken, doe het dan! Herhaal uzelf niet, anders zult u merken dat u meerdere plaatsen moet updaten wanneer u één ding wilt veranderen.

**Slecht:**

```javascript
function showDeveloperList(developers) {
  developers.forEach(developer => {
    const expectedSalary = developer.calculateExpectedSalary();
    const experience = developer.getExperience();
    const githubLink = developer.getGithubLink();
    const data = {
      expectedSalary,
      experience,
      githubLink
    };

    render(data);
  });
}

function showManagerList(managers) {
  managers.forEach(manager => {
    const expectedSalary = manager.calculateExpectedSalary();
    const experience = manager.getExperience();
    const portfolio = manager.getMBAProjects();
    const data = {
      expectedSalary,
      experience,
      portfolio
    };

    render(data);
  });
}
```

**Goed:**

```javascript
function showEmployeeList(employees) {
  employees.forEach(employee => {
    const expectedSalary = employee.calculateExpectedSalary();
    const experience = employee.getExperience();

    const data = {
      expectedSalary,
      experience
    };

    switch (employee.type) {
      case "manager":
        data.portfolio = employee.getMBAProjects();
        break;
      case "developer":
        data.githubLink = employee.getGithubLink();
        break;
    }

    render(data);
  });
}
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Zet standaard objecten met Object.assign

**Slecht:**

```javascript
const menuConfig = {
  title: null,
  body: "Bar",
  buttonText: null,
  cancellable: true
};

function createMenu(config) {
  config.title = config.title || "Foo";
  config.body = config.body || "Bar";
  config.buttonText = config.buttonText || "Baz";
  config.cancellable =
    config.cancellable !== undefined ? config.cancellable : true;
}

createMenu(menuConfig);
```

**Goed:**

```javascript
const menuConfig = {
  title: "Order",
  // User did not include 'body' key
  buttonText: "Send",
  cancellable: true
};

function createMenu(config) {
  let finalConfig = Object.assign(
    {
      title: "Foo",
      body: "Bar",
      buttonText: "Baz",
      cancellable: true
    },
    config
  );
  return finalConfig
  // config now equals: {title: "Order", body: "Bar", buttonText: "Send", cancellable: true}
  // ...
}

createMenu(menuConfig);
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Gebruik geen vlaggen als functie parameters

Flags vertellen uw gebruiker dat deze functie meer dan één ding doet. Functies moeten één ding doen. Splits uw functies op als ze verschillende codepaden volgen op basis van een boolean.

**Slecht:**

```javascript
function createFile(name) {
  fs.create(name);
}

function createTempFile(name) {
  createFile(`./temp/${name}`);
}
```

**Goed:**

```javascript
function createFile(name, temp) {
  if (temp) {
    fs.create(`./temp/${name}`);
  } else {
    fs.create(name);
  }
}
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Vermijd bijwerkingen (onderdeel 1)

Een functie produceert een neveneffect als het iets anders doet dan een waarde in
nemen en een andere waarde of waarden retourneren. Een neveneffect kan zijn: schrijven naar een bestand,
een globale variabele wijzigen of per ongeluk al uw geld naar een
vreemde overmaken.

Nu moet je af en toe bijwerkingen in een programma hebben. Zoals in het vorige
voorbeeld, moet je misschien naar een bestand schrijven. Wat je wilt doen is om te
centraliseren waar je dit doet. Heb niet meerdere functies en klassen
die naar een bepaald bestand schrijven. Heb één service die het doet. Eén en slechts één.

Het belangrijkste punt is om veelvoorkomende valkuilen te vermijden, zoals het delen van status tussen objecten
zonder enige structuur, het gebruiken van veranderlijke gegevenstypen die door alles kunnen worden beschreven,
en het niet centraliseren van waar uw bijwerkingen optreden. Als u dit kunt doen, zult u
gelukkiger zijn dan de overgrote meerderheid van de andere programmeurs.

**Slecht:**

```javascript
// Global variable referenced by following function.
// If we had another function that used this name, now it'd be an array and it could break it.
let name = "Ryan McDermott";

function splitIntoFirstAndLastName() {
  name = name.split(" ");
}

splitIntoFirstAndLastName();

console.log(name); // ['Ryan', 'McDermott'];
```

**Goed:**

```javascript
function splitIntoFirstAndLastName(name) {
  return name.split(" ");
}

const name = "Ryan McDermott";
const newName = splitIntoFirstAndLastName(name);

console.log(name); // 'Ryan McDermott';
console.log(newName); // ['Ryan', 'McDermott'];
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Vermijd bijwerkingen (onderdeel 2)

In JavaScript zijn sommige waarden onveranderlijk (immutable) en sommige zijn veranderbaar 
(mutable). Objecten en arrays zijn twee soorten veranderbare waarden, dus het is belangrijk 
om ze voorzichtig te behandelen wanneer ze als parameters aan een functie worden doorgegeven. Een 
JavaScript-functie kan de eigenschappen van een object wijzigen of de inhoud van 
een array aanpassen, wat elders gemakkelijk bugs kan veroorzaken.

Stel dat er een functie is die een arrayparameter accepteert die een 
winkelwagentje vertegenwoordigt. Als de functie een wijziging aanbrengt in die winkelwagenarray - 
door bijvoorbeeld een artikel toe te voegen om te kopen - dan zal elke andere functie die 
diezelfde `cart`-array gebruikt, worden beïnvloed door deze toevoeging. Dat kan 
geweldig zijn, maar het kan ook slecht zijn. Laten we ons een slechte situatie voorstellen:

De gebruiker klikt op de knop 'Aankopen', die een 'aankoop'-functie aanroept die
een netwerkverzoek genereert en de 'winkelwagen'-array naar de server stuurt. Vanwege
een slechte netwerkverbinding moet de 'aankoop'-functie het verzoek steeds opnieuw proberen. Wat nu als de gebruiker in de tussentijd per ongeluk op de knop 'Toevoegen aan winkelwagen'
klikt op een item dat hij eigenlijk niet wil voordat het netwerkverzoek begint?
Als dat gebeurt en het netwerkverzoek begint, dan zal die aankoopfunctie
het per ongeluk toegevoegde item verzenden omdat de 'winkelwagen'-array is gewijzigd.

Een geweldige oplossing zou zijn dat de `addItemToCart`-functie altijd de 
`winkelwagen` kloont, bewerkt en de kloon retourneert. Dit zou ervoor zorgen dat functies die nog steeds de oude winkelwagen gebruiken, niet worden beïnvloed door de wijzigingen.

Bij deze aanpak moeten twee kanttekeningen worden geplaatst:

1. Er kunnen gevallen zijn waarin u het invoerobject daadwerkelijk wilt wijzigen, maar wanneer u deze programmeerpraktijk toepast, zult u merken dat die gevallen vrij zeldzaam zijn. De meeste dingen kunnen worden gerefactored zodat ze geen bijwerkingen hebben!

2. Het klonen van grote objecten kan erg duur zijn in termen van prestaties. Gelukkig is dit in de praktijk geen groot probleem omdat er [geweldige bibliotheken](https://facebook.github.io/immutable-js/) zijn die dit soort programmeeraanpak snel en niet zo geheugenintensief maken als het zou zijn als u handmatig objecten en arrays zou klonen.

**Slecht:**

```javascript
const addItemToCart = (cart, item) => {
  cart.push({ item, date: Date.now() });
};
```

**Goed:**

```javascript
const addItemToCart = (cart, item) => {
  return [...cart, { item, date: Date.now() }];
};
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Encapsuleer "conditionals"

**Slecht:**

```javascript
if (fsm.state === "fetching" && isEmpty(listNode)) {
  // ...
}
```

**Goed:**

```javascript
function shouldShowSpinner(fsm, listNode) {
  return fsm.state === "fetching" && isEmpty(listNode);
}

if (shouldShowSpinner(fsmInstance, listNodeInstance)) {
  // ...
}
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Vermijd "conditionals"

Dit lijkt een onmogelijke taak. Als je dit voor het eerst hoort, zeggen de meeste mensen:
"Hoe kan ik iets doen zonder een `if`-statement?" Het antwoord is dat
je polymorfisme kunt gebruiken om in veel gevallen dezelfde taak te bereiken. De tweede
vraag is meestal: "Nou, dat is geweldig, maar waarom zou ik dat willen doen?" Het
antwoord is een eerder concept van schone code dat we hebben geleerd: een functie mag maar
één ding doen. Wanneer je klassen en functies hebt met `if`-statements,
vertel je je gebruiker dat je functie meer dan één ding doet. Onthoud,
doe maar één ding.

**Slecht:**

```javascript
class Airplane {
  // ...
  getCruisingAltitude() {
    switch (this.type) {
      case "777":
        return this.getMaxAltitude() - this.getPassengerCount();
      case "Air Force One":
        return this.getMaxAltitude();
      case "Cessna":
        return this.getMaxAltitude() - this.getFuelExpenditure();
    }
  }
}
```

**Goed:**

```javascript
class Airplane {
  // ...
}

class Boeing777 extends Airplane {
  // ...
  getCruisingAltitude() {
    return this.getMaxAltitude() - this.getPassengerCount();
  }
}

class AirForceOne extends Airplane {
  // ...
  getCruisingAltitude() {
    return this.getMaxAltitude();
  }
}

class Cessna extends Airplane {
  // ...
  getCruisingAltitude() {
    return this.getMaxAltitude() - this.getFuelExpenditure();
  }
}
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Overoptimaliseer niet

Moderne browsers voeren veel optimalisatie uit onder de motorkap tijdens runtime. Vaak verspilt u uw tijd als u optimaliseert. [Er zijn goede
bronnen](https://github.com/petkaantonov/bluebird/wiki/Optimization-killers)
om te zien waar de optimalisatie tekortschiet. Richt u daar in de tussentijd op, totdat
ze zijn opgelost als dat kan.

**Slecht:**

```javascript
// On old browsers, each iteration with uncached `list.length` would be costly
// because of `list.length` recomputation. In modern browsers, this is optimized.
for (let i = 0, len = list.length; i < len; i++) {
  // ...
}
```

**Goed:**

```javascript
for (let i = 0; i < list.length; i++) {
  // ...
}
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Verwijder dode code

Dode code is net zo erg als dubbele code. Er is geen reden om het in
je codebase te houden. Als het niet wordt aangeroepen, verwijder het dan! Het zal nog steeds veilig zijn
in je versiegeschiedenis als je het nog nodig hebt.

**Slecht:**

```javascript
function oldRequestModule(url) {
  // ...
}

function newRequestModule(url) {
  // ...
}

const req = newRequestModule;
inventoryTracker("apples", req, "www.inventory-awesome.io");
```

**Goed:**

```javascript
function newRequestModule(url) {
  // ...
}

const req = newRequestModule;
inventoryTracker("apples", req, "www.inventory-awesome.io");
```

**[⬆ terug naar boven](#inhoudsopgave)**

## **Objecten and Data Structuren**

### Gebruik getters en setters

Getters en setters gebruiken om toegang te krijgen tot gegevens over objecten kan beter zijn dan simpelweg
zoeken naar een eigenschap van een object. "Waarom?", vraagt ​​u zich misschien af. Nou, hier is een
ongeorganiseerde lijst met redenen waarom:

- Als u meer wilt doen dan alleen een objecteigenschap ophalen, hoeft u niet elke accessor in uw codebase op te zoeken en te wijzigen.
- Maakt het toevoegen van validatie eenvoudig bij het uitvoeren van een `set`.
- Encapsuleert de interne representatie.
- Gemakkelijk om logging en foutafhandeling toe te voegen bij het ophalen en instellen.
- U kunt de eigenschappen van uw object lazy loaden, bijvoorbeeld door ze van een server te halen.

**Slecht:**

```javascript
function makeBankAccount() {
  // ...

  return {
    balance: 0
    // ...
  };
}

const account = makeBankAccount();
account.balance = 100;
```

**Goed:**

```javascript
function makeBankAccount() {
  // this one is private
  let balance = 0;

  // a "getter", made public via the returned object below
  function getBalance() {
    return balance;
  }

  // a "setter", made public via the returned object below
  function setBalance(amount) {
    // ... validate before updating the balance
    balance = amount;
  }

  return {
    // ...
    getBalance,
    setBalance
  };
}

const account = makeBankAccount();
account.setBalance(100);
```

**[⬆ terug naar boven](#inhoudsopgave)**

## **Classes**

### Geef de voorkeur aan ES2015/ES6-klassen boven gewone ES5-functies

Het is erg moeilijk om leesbare klasse-overerving, constructie en methodedefinities te krijgen voor klassieke ES5-klassen. Als u overerving nodig hebt (en wees u ervan bewust
dat u dat misschien niet hebt), geef dan de voorkeur aan ES2015/ES6-klassen. Geef echter de voorkeur aan kleine functies boven
klassen totdat u merkt dat u grotere en complexere objecten nodig hebt.

**Slecht:**

```javascript
const Animal = function(age) {
  if (!(this instanceof Animal)) {
    throw new Error("Instantiate Animal with `new`");
  }

  this.age = age;
};

Animal.prototype.move = function move() {};

const Mammal = function(age, furColor) {
  if (!(this instanceof Mammal)) {
    throw new Error("Instantiate Mammal with `new`");
  }

  Animal.call(this, age);
  this.furColor = furColor;
};

Mammal.prototype = Object.create(Animal.prototype);
Mammal.prototype.constructor = Mammal;
Mammal.prototype.liveBirth = function liveBirth() {};

const Human = function(age, furColor, languageSpoken) {
  if (!(this instanceof Human)) {
    throw new Error("Instantiate Human with `new`");
  }

  Mammal.call(this, age, furColor);
  this.languageSpoken = languageSpoken;
};

Human.prototype = Object.create(Mammal.prototype);
Human.prototype.constructor = Human;
Human.prototype.speak = function speak() {};
```

**Goed:**

```javascript
class Animal {
  constructor(age) {
    this.age = age;
  }

  move() {
    /* ... */
  }
}

class Mammal extends Animal {
  constructor(age, furColor) {
    super(age);
    this.furColor = furColor;
  }

  liveBirth() {
    /* ... */
  }
}

class Human extends Mammal {
  constructor(age, furColor, languageSpoken) {
    super(age, furColor);
    this.languageSpoken = languageSpoken;
  }

  speak() {
    /* ... */
  }
}
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Gebruik method chaining

Dit patroon is erg handig in JavaScript en je ziet het in veel bibliotheken zoals
jQuery en Lodash. Het zorgt ervoor dat je code expressief is en minder omslachtig.
Daarom zeg ik: gebruik method chaining en kijk hoe schoon je code
zal zijn. In je class functions, retourneer je gewoon `this` aan het einde van elke functie,
en je kunt er verdere class methods aan koppelen.

**Slecht:**

```javascript
class Car {
  constructor(make, model, color) {
    this.make = make;
    this.model = model;
    this.color = color;
  }

  setMake(make) {
    this.make = make;
  }

  setModel(model) {
    this.model = model;
  }

  setColor(color) {
    this.color = color;
  }

  save() {
    console.log(this.make, this.model, this.color);
  }
}

const car = new Car("Ford", "F-150", "red");
car.setColor("pink");
car.save();
```

**Goed:**

```javascript
class Car {
  constructor(make, model, color) {
    this.make = make;
    this.model = model;
    this.color = color;
  }

  setMake(make) {
    this.make = make;
    // NOTE: Returning this for chaining
    return this;
  }

  setModel(model) {
    this.model = model;
    // NOTE: Returning this for chaining
    return this;
  }

  setColor(color) {
    this.color = color;
    // NOTE: Returning this for chaining
    return this;
  }

  save() {
    console.log(this.make, this.model, this.color);
    // NOTE: Returning this for chaining
    return this;
  }
}

const car = new Car("Ford", "F-150", "red").setColor("pink").save();
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Geef de voorkeur aan compositie boven overerving

Zoals beroemd gesteld in [_Design Patterns_](https://en.wikipedia.org/wiki/Design_Patterns) door de Gang of Four,
moet je compositie verkiezen boven overerving waar je kunt. Er zijn veel
goede redenen om overerving te gebruiken en veel goede redenen om compositie te gebruiken.
Het belangrijkste punt voor deze stelregel is dat als je geest instinctief voor
overerving kiest, probeer dan te bedenken of compositie je probleem beter zou kunnen modelleren. In sommige
gevallen kan dat.

U vraagt ​​zich misschien af: "Wanneer moet ik overerving gebruiken?" Het
hangt af van uw probleem, maar dit is een behoorlijke lijst van wanneer overerving
meer zin heeft dan compositie:

1. Je erfenis vertegenwoordigt een "is-a"-relatie en geen "has-a"- relatie (Mens->Dier vs. Gebruiker->Gebruikersgegevens).
2. Je kunt code van de basisklassen hergebruiken (Mensen kunnen bewegen zoals alle dieren).
3. Je wilt globale wijzigingen aanbrengen in afgeleide klassen door een basisklasse te wijzigen. (Verander het calorieverbruik van alle dieren wanneer ze bewegen).

**Slecht:**

```javascript
class Employee {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  // ...
}

// Bad because Employees "have" tax data. EmployeeTaxData is not a type of Employee
class EmployeeTaxData extends Employee {
  constructor(ssn, salary) {
    super();
    this.ssn = ssn;
    this.salary = salary;
  }

  // ...
}
```

**Goed:**

```javascript
class EmployeeTaxData {
  constructor(ssn, salary) {
    this.ssn = ssn;
    this.salary = salary;
  }

  // ...
}

class Employee {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  setTaxData(ssn, salary) {
    this.taxData = new EmployeeTaxData(ssn, salary);
  }
  // ...
}
```

**[⬆ terug naar boven](#inhoudsopgave)**

## **SOLID**

### Single Responsibility Principle (SRP)

Zoals vermeld in Clean Code, "Er mag nooit meer dan één reden zijn voor een klasse om te veranderen". Het is verleidelijk om een ​​klasse vol te proppen met veel functionaliteit, zoals wanneer je maar één koffer mee mag nemen op je vlucht. Het probleem hiermee is dat je klasse niet conceptueel samenhangend is en dat het veel redenen geeft om te veranderen. Het is belangrijk om het aantal keren dat je een klasse moet veranderen te minimaliseren. Het is belangrijk omdat als er te veel functionaliteit in één klasse zit en je een deel ervan wijzigt, het moeilijk kan zijn om te begrijpen hoe dat andere afhankelijke modules in je codebase zal beïnvloeden.

**Slecht:**

```javascript
class UserSettings {
  constructor(user) {
    this.user = user;
  }

  changeSettings(settings) {
    if (this.verifyCredentials()) {
      // ...
    }
  }

  verifyCredentials() {
    // ...
  }
}
```

**Goed:**

```javascript
class UserAuth {
  constructor(user) {
    this.user = user;
  }

  verifyCredentials() {
    // ...
  }
}

class UserSettings {
  constructor(user) {
    this.user = user;
    this.auth = new UserAuth(user);
  }

  changeSettings(settings) {
    if (this.auth.verifyCredentials()) {
      // ...
    }
  }
}
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Open/Closed Principle (OCP)

Zoals Bertrand Meyer stelt: "software-entiteiten (klassen, modules, functies,
enz.) moeten open zijn voor uitbreiding, maar gesloten voor modificatie." Wat
betekent dat eigenlijk? Dit principe stelt in principe dat u gebruikers moet toestaan ​​om nieuwe functionaliteiten toe te voegen zonder bestaande code te veranderen.

**Slecht:**

```javascript
class AjaxAdapter extends Adapter {
  constructor() {
    super();
    this.name = "ajaxAdapter";
  }
}

class NodeAdapter extends Adapter {
  constructor() {
    super();
    this.name = "nodeAdapter";
  }
}

class HttpRequester {
  constructor(adapter) {
    this.adapter = adapter;
  }

  fetch(url) {
    if (this.adapter.name === "ajaxAdapter") {
      return makeAjaxCall(url).then(response => {
        // transform response and return
      });
    } else if (this.adapter.name === "nodeAdapter") {
      return makeHttpCall(url).then(response => {
        // transform response and return
      });
    }
  }
}

function makeAjaxCall(url) {
  // request and return promise
}

function makeHttpCall(url) {
  // request and return promise
}
```

**Goed:**

```javascript
class AjaxAdapter extends Adapter {
  constructor() {
    super();
    this.name = "ajaxAdapter";
  }

  request(url) {
    // request and return promise
  }
}

class NodeAdapter extends Adapter {
  constructor() {
    super();
    this.name = "nodeAdapter";
  }

  request(url) {
    // request and return promise
  }
}

class HttpRequester {
  constructor(adapter) {
    this.adapter = adapter;
  }

  fetch(url) {
    return this.adapter.request(url).then(response => {
      // transform response and return
    });
  }
}
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Liskov Substitution Principle (LSP)

Dit is een angstaanjagende term voor een heel eenvoudig concept. Het is formeel gedefinieerd als "Als S
een subtype van T is, dan kunnen objecten van type T vervangen worden door objecten van type S
(d.w.z. objecten van type S kunnen objecten van type T vervangen) zonder enige
wenselijke eigenschappen van dat programma te veranderen (correctheid, uitgevoerde taak,
enz.)." Dat is een nog angstaanjagendere definitie.

De beste verklaring hiervoor is als je een bovenliggende klasse en een onderliggende klasse hebt,
dan kunnen de basisklasse en onderliggende klasse door elkaar worden gebruikt zonder
onjuiste resultaten te krijgen. Dit kan nog steeds verwarrend zijn, dus laten we eens kijken naar het
klassieke Square-Rectangle-voorbeeld. Wiskundig gezien is een vierkant een rechthoek, maar
als je het modelleert met behulp van de "is-a"-relatie via overerving, kom je snel
in de problemen.

**Slecht:**

```javascript
class Rectangle {
  constructor() {
    this.width = 0;
    this.height = 0;
  }

  setColor(color) {
    // ...
  }

  render(area) {
    // ...
  }

  setWidth(width) {
    this.width = width;
  }

  setHeight(height) {
    this.height = height;
  }

  getArea() {
    return this.width * this.height;
  }
}

class Square extends Rectangle {
  setWidth(width) {
    this.width = width;
    this.height = width;
  }

  setHeight(height) {
    this.width = height;
    this.height = height;
  }
}

function renderLargeRectangles(rectangles) {
  rectangles.forEach(rectangle => {
    rectangle.setWidth(4);
    rectangle.setHeight(5);
    const area = rectangle.getArea(); // BAD: Returns 25 for Square. Should be 20.
    rectangle.render(area);
  });
}

const rectangles = [new Rectangle(), new Rectangle(), new Square()];
renderLargeRectangles(rectangles);
```

**Goed:**

```javascript
class Shape {
  setColor(color) {
    // ...
  }

  render(area) {
    // ...
  }
}

class Rectangle extends Shape {
  constructor(width, height) {
    super();
    this.width = width;
    this.height = height;
  }

  getArea() {
    return this.width * this.height;
  }
}

class Square extends Shape {
  constructor(length) {
    super();
    this.length = length;
  }

  getArea() {
    return this.length * this.length;
  }
}

function renderLargeShapes(shapes) {
  shapes.forEach(shape => {
    const area = shape.getArea();
    shape.render(area);
  });
}

const shapes = [new Rectangle(4, 5), new Rectangle(4, 5), new Square(5)];
renderLargeShapes(shapes);
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Interface Segregation Principle (ISP)

JavaScript heeft geen interfaces, dus dit principe is niet zo strikt van toepassing
als andere. Het is echter belangrijk en relevant, zelfs met het gebrek aan
typesysteem van JavaScript.

ISP stelt dat "Clients niet gedwongen moeten worden om afhankelijk te zijn van interfaces die
ze niet gebruiken." Interfaces zijn impliciete contracten in JavaScript vanwege
duck typing.

Een goed voorbeeld om naar te kijken dat dit principe in JavaScript demonstreert, is voor
klassen die grote instellingenobjecten nodig hebben. Het is voordelig om clients niet te laten instellen
enorme hoeveelheden opties, omdat ze meestal niet
alle instellingen nodig hebben. Door ze optioneel te maken, voorkom je dat je een
"dikke interface" hebt.

**Slecht:**

```javascript
class DOMTraverser {
  constructor(settings) {
    this.settings = settings;
    this.setup();
  }

  setup() {
    this.rootNode = this.settings.rootNode;
    this.settings.animationModule.setup();
  }

  traverse() {
    // ...
  }
}

const $ = new DOMTraverser({
  rootNode: document.getElementsByTagName("body"),
  animationModule() {} // Most of the time, we won't need to animate when traversing.
  // ...
});
```

**Goed:**

```javascript
class DOMTraverser {
  constructor(settings) {
    this.settings = settings;
    this.options = settings.options;
    this.setup();
  }

  setup() {
    this.rootNode = this.settings.rootNode;
    this.setupOptions();
  }

  setupOptions() {
    if (this.options.animationModule) {
      // ...
    }
  }

  traverse() {
    // ...
  }
}

const $ = new DOMTraverser({
  rootNode: document.getElementsByTagName("body"),
  options: {
    animationModule() {}
  }
});
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Dependency Inversion Principle (DIP)

Dit principe stelt twee essentiële dingen:

1. Hoogwaardige modules zouden niet afhankelijk moeten zijn van laagwaardige modules. Beide zouden afhankelijk moeten zijn van abstracties.
2. Abstracties zouden niet afhankelijk moeten zijn van details. Details zouden afhankelijk moeten zijn van abstracties.

Dit kan in eerste instantie moeilijk te begrijpen zijn, maar als je met AngularJS hebt gewerkt,
heb je een implementatie van dit principe gezien in de vorm van Dependency
Injection (DI). Hoewel het geen identieke concepten zijn, zorgt DIP ervoor dat modules op hoog niveau de details van hun modules op laag niveau niet kennen en ze niet kunnen instellen.
Het kan dit bereiken via DI. Een groot voordeel hiervan is dat het de
koppeling tussen modules vermindert. Koppeling is een heel slecht ontwikkelingspatroon omdat het je code moeilijk te refactoren maakt.

Zoals eerder vermeld, heeft JavaScript geen interfaces, dus de abstracties
waarvan afhankelijk is, zijn impliciete contracten. Dat wil zeggen, de methoden
en eigenschappen die een object/klasse blootstelt aan een ander object/klasse. In het
voorbeeld hieronder is het impliciete contract dat elke Request-module voor een
`InventoryTracker` een `requestItems`-methode zal hebben.

**Slecht:**

```javascript
class InventoryRequester {
  constructor() {
    this.REQ_METHODS = ["HTTP"];
  }

  requestItem(item) {
    // ...
  }
}

class InventoryTracker {
  constructor(items) {
    this.items = items;

    // BAD: We have created a dependency on a specific request implementation.
    // We should just have requestItems depend on a request method: `request`
    this.requester = new InventoryRequester();
  }

  requestItems() {
    this.items.forEach(item => {
      this.requester.requestItem(item);
    });
  }
}

const inventoryTracker = new InventoryTracker(["apples", "bananas"]);
inventoryTracker.requestItems();
```

**Goed:**

```javascript
class InventoryTracker {
  constructor(items, requester) {
    this.items = items;
    this.requester = requester;
  }

  requestItems() {
    this.items.forEach(item => {
      this.requester.requestItem(item);
    });
  }
}

class InventoryRequesterV1 {
  constructor() {
    this.REQ_METHODS = ["HTTP"];
  }

  requestItem(item) {
    // ...
  }
}

class InventoryRequesterV2 {
  constructor() {
    this.REQ_METHODS = ["WS"];
  }

  requestItem(item) {
    // ...
  }
}

// By constructing our dependencies externally and injecting them, we can easily
// substitute our request module for a fancy new one that uses WebSockets.
const inventoryTracker = new InventoryTracker(
  ["apples", "bananas"],
  new InventoryRequesterV2()
);
inventoryTracker.requestItems();
```

**[⬆ terug naar boven](#inhoudsopgave)**

## **Testen**

Testen is belangrijker dan verzenden. Als je geen tests of een
onvoldoende hoeveelheid hebt, dan weet je niet zeker of je elke keer dat je code verzendt, niets kapot hebt gemaakt. Beslissen wat een voldoende hoeveelheid is, is aan je team, maar met 100% dekking (alle statements en branches) bereik je een zeer hoog vertrouwen en gemoedsrust voor de ontwikkelaar. Dit betekent dat je naast een geweldig testframework ook een
[goede dekkingstool](https://gotwarlost.github.io/istanbul/) moet gebruiken.

Er is geen excuus om geen tests te schrijven. Er zijn [genoeg goede JS-testframeworks](https://jstherightway.org/#testing-tools), dus zoek er een die je team prefereert.
Wanneer je er een vindt die voor je team werkt, streef er dan naar om altijd tests te schrijven
voor elke nieuwe feature/module die je introduceert. Als je voorkeursmethode
Test Driven Development (TDD) is, is dat geweldig, maar het belangrijkste is om er gewoon voor te zorgen
dat je je dekkingsdoelen bereikt voordat je een feature lanceert,
of een bestaande feature refactort.

## **Munteenheid**

### Gebruik Promises, geen callbacks

Callbacks zijn niet schoon en veroorzaken buitensporige hoeveelheden nesting. Met ES2015/ES6,
Promises zijn een ingebouwd globaal type. Gebruik ze!

**Slecht:**

```javascript
import { get } from "request";
import { writeFile } from "fs";

get(
  "https://en.wikipedia.org/wiki/Robert_Cecil_Martin",
  (requestErr, response, body) => {
    if (requestErr) {
      console.error(requestErr);
    } else {
      writeFile("article.html", body, writeErr => {
        if (writeErr) {
          console.error(writeErr);
        } else {
          console.log("File written");
        }
      });
    }
  }
);
```

**Goed:**

```javascript
import { get } from "request-promise";
import { writeFile } from "fs-extra";

get("https://en.wikipedia.org/wiki/Robert_Cecil_Martin")
  .then(body => {
    return writeFile("article.html", body);
  })
  .then(() => {
    console.log("File written");
  })
  .catch(err => {
    console.error(err);
  });
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Async/Await zijn zelfs schoner dan Promises

Promises zijn een heel schoon alternatief voor callbacks, maar ES2017/ES8 brengt async en await
die een nog schonere oplossing bieden. Het enige dat u nodig hebt is een functie die voorafgegaan wordt
door een `async`-trefwoord, en dan kunt u uw logica dwingend schrijven zonder
een `then`-keten van functies. Gebruik dit als u vandaag nog kunt profiteren van ES2017/ES8-functies!

**Slecht:**

```javascript
import { get } from "request-promise";
import { writeFile } from "fs-extra";

get("https://en.wikipedia.org/wiki/Robert_Cecil_Martin")
  .then(body => {
    return writeFile("article.html", body);
  })
  .then(() => {
    console.log("File written");
  })
  .catch(err => {
    console.error(err);
  });
```

**Goed:**

```javascript
import { get } from "request-promise";
import { writeFile } from "fs-extra";

async function getCleanCodeArticle() {
  try {
    const body = await get(
      "https://en.wikipedia.org/wiki/Robert_Cecil_Martin"
    );
    await writeFile("article.html", body);
    console.log("File written");
  } catch (err) {
    console.error(err);
  }
}

getCleanCodeArticle()
```

**[⬆ terug naar boven](#inhoudsopgave)**

## **Error Handelen**

Gegooide fouten zijn een goede zaak! Ze betekenen dat de runtime succesvol
heeft geïdentificeerd wanneer er iets in uw programma is misgegaan en u dit laat weten
door de uitvoering van de functie op de huidige stack te stoppen, het
proces te beëindigen (in Node) en u in de console te informeren met een stack trace.

### Negeer geen caught errors

Niets doen met een opgevangen fout geeft je niet de mogelijkheid om ooit te repareren
of te reageren op de fout. Het loggen van de fout naar de console (`console.log`)
is niet veel beter, omdat het vaak verloren kan gaan in een zee van dingen die naar de console worden afgedrukt. Als je een stukje code in een `try/catch` verpakt, betekent dit dat je
denkt dat er een fout kan optreden en daarom moet je een plan hebben,
of een codepad maken, voor wanneer de fout optreedt.

**Slecht:**

```javascript
try {
  functionThatMightThrow();
} catch (error) {
  console.log(error);
}
```

**Goed:**

```javascript
try {
  functionThatMightThrow();
} catch (error) {
  // One option (more noisy than console.log):
  console.error(error);
  // Another option:
  notifyUserOfError(error);
  // Another option:
  reportErrorToService(error);
  // OR do all three!
}
```

### Negeer geen afgewezen promises

Om dezelfde reden moet u de fouten die zijn caught in `try/catch` niet negeren.

**Slecht:**

```javascript
getdata()
  .then(data => {
    functionThatMightThrow(data);
  })
  .catch(error => {
    console.log(error);
  });
```

**Goed:**

```javascript
getdata()
  .then(data => {
    functionThatMightThrow(data);
  })
  .catch(error => {
    // One option (more noisy than console.log):
    console.error(error);
    // Another option:
    notifyUserOfError(error);
    // Another option:
    reportErrorToService(error);
    // OR do all three!
  });
```

**[⬆ terug naar boven](#inhoudsopgave)**

## **Commentaar**

### Geef alleen commentaar op zaken die een complexe bedrijfslogica hebben.

Commentaar is een verontschuldiging, geen vereiste. Goede code documenteert zichzelf _meestal_.

**Slecht:**

```javascript
function hashIt(data) {
  // The hash
  let hash = 0;

  // Length of string
  const length = data.length;

  // Loop through every character in data
  for (let i = 0; i < length; i++) {
    // Get character code.
    const char = data.charCodeAt(i);
    // Make the hash
    hash = (hash << 5) - hash + char;
    // Convert to 32-bit integer
    hash &= hash;
  }
}
```

**Goed:**

```javascript
function hashIt(data) {
  let hash = 0;
  const length = data.length;

  for (let i = 0; i < length; i++) {
    const char = data.charCodeAt(i);
    hash = (hash << 5) - hash + char;

    // Convert to 32-bit integer
    hash &= hash;
  }
}
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Laat geen uit commentaar gehaalde code in uw codebase staan

Versiebeheer bestaat niet voor niets. Laat oude code in je geschiedenis staan.

**Slecht:**

```javascript
doStuff();
// doOtherStuff();
// doSomeMoreStuff();
// doSoMuchStuff();
```

**Goed:**

```javascript
doStuff();
```

**[⬆ terug naar boven](#inhoudsopgave)**

### Vermijd positiemarkeringen

Ze voegen meestal alleen maar ruis toe. Laat de functies en variabelenamen samen met de
juiste inspringing en opmaak de visuele structuur aan uw code geven. Echter voor hoofdzaken maak je kleine kopjes.

**Slecht:**

```javascript
////////////////////////////////////////////////////////////////////////////////
// Scope Model Instantiation
////////////////////////////////////////////////////////////////////////////////
$scope.model = {
  menu: "foo",
  nav: "bar"
};

////////////////////////////////////////////////////////////////////////////////
// Action setup
////////////////////////////////////////////////////////////////////////////////
const actions = function() {
  // ...
};
```

**Goed:**

```javascript
///////////////////////////////
// Scope Model Instantiation //
///////////////////////////////
$scope.model = {
  menu: "foo",
  nav: "bar"
};

//////////////////
// Action setup //
//////////////////
const actions = function() {
  // ...
};
```

**[⬆ terug naar boven](#inhoudsopgave)**