## Inhoudsopgave
1. [Documentatie](#documentatie)
2. [Project Voortgang](#project-voortgang)
3. [Fase 1](#fase-1)
4. [Fase 2](#fase-2)
5. [List of Requirements](#list-of-requirements)
6. [Overzicht schema API's](#overzicht-schema-api's)
7. [Feedback](#feedback)
8. [Toekomstige Functionaliteiten](#toekomstige-functionaliteiten)


## Documentatie

### Links naar verschillende platformen die wij gebruiken
[Figma link](https://www.figma.com/design/3OAuN2IeLESEPVOFF2RBT9/Lowfi-wireframes-Tech?node-id=0-1&t=9FvgBj6m6uY5arpc-1)


## Project Voortgang

### Algemeen

*   [x] Regelmatige code reviews inplannen (feedback lessen(soms online))
*   [x] Documentatie bijwerken in de GitHub repository (README, etc.) (Kaylee)
*   [x] Overlegmomenten plannen tussen frontend en backend developers (Elke vrijdag)

### Week 3

#### Frontend (Tess & Mick)

*   [x] Oriënteren op bestaande matching websites en functionaliteiten (Mick)
*   [x] Gebruikersbelangen onderzoeken (wat verwachten gebruikers van een tattoo matching website?) (Tess)
*   [x] Lo-fi wireframes maken voor de belangrijkste pagina's (homepage, zoekresultaten, profiel, etc.) (Tess uitwerken)
*   [x] Style guide onderzoek (Mick)
*   [x] Doelgroep specificeren (leeftijd, interesses, etc.) (Mick)

#### Backend (Kaylee & Christian)

*   [x] Technische analyse van de benodigde functionaliteiten (API's, database structuur, etc.)
*   [x] Keuze maken voor de database (MongoDB) en framework (NodeJS)
*   [x] Opzetten van de basisstructuur van de backend applicatie (Christian)

#### Algemeen (Frontend & Backend)

*   [x] Job stories opstellen (als \[gebruiker], wil ik \[doel] zodat \[reden])
*   [x] Begin Lo-fi wireframes maken

### Week 4

#### Frontend (Tess & Mick)

*   [x] Visualisatie stijlblad verder uitwerken (kleuren, typografie, componenten) (Mick)
*   [x] Componenten inventarisatie (welke herbruikbare componenten zijn er nodig?) (Mick)
*   [x] Beginnen met het opzetten van de basisstructuur van de frontend (HTML, CSS, JavaScript) (Mick)

#### Backend (Kaylee & Christian)

*   [x] Samenwerking bepalen (welke componenten worden gedeeld, wie is verantwoordelijk voor wat?) (Kaylee)
*   [x] Bestanden aanmaken in GitHub (project structuur, .gitignore, etc.) (Kaylee)
*   [x] API onderzoek (Unsplash, Camera API - indien nodig, andere relevante API's) (Kaylee)
*   [x] Database schema ontwerpen (Christian)

#### Algemeen (Frontend & Backend)

*   [x] Coding standards opstellen (ESLint, Prettier) (Tess & Kaylee)

### Week 5

#### Frontend (Tess & Mick)

*   [x] Wireframes verder verbeelden (meer detail, interactie prototypen) (Mick)
*   [x] Vragenlijst opstellen voor gebruikersfeedback over de wireframes (Tess)
*   [x] Login en registratie pagina ontwikkelen (HTML, CSS, JavaScript) (Mick)
*   [x] Implementatie van basis componenten starten (Mick)

#### Backend (Kaylee & Christian)

*   [x] Camera API integratie verder uitwerken (functionaliteit voor het uploaden van afbeeldingen) (Kaylee)
*   [x] Login en registratie endpoints maken (Christian)
*   [x] Authenticatie middleware implementeren (Kaylee)
*   [x] Database connectie opzetten (Christian)

### Week 6

#### Frontend (Tess & Mick)

*   [x] Visualisatie op website verder toevoegen d.m.v. CSS en JavaScript
*   [x] Beginnen met het integreren van de API endpoints voor login en registratie (Mick)

#### Backend (Kaylee & Christian)

*   [x] Prioriteiten op een rij zetten voor de verdere ontwikkeling (Kaylee)
*   [x] Templating engine kiezen en integreren (bijv. Handlebars, EJS) (Christian)
*   [x] Routes aanmaken voor de belangrijkste pagina's (homepage, zoekresultaten, profiel, etc.) (Christian)
*   [x] Code opschonen en refactoren (Kaylee)

#### Algemeen (Frontend & Backend)

*   [x] Componenten testen en optimaliseren

### Week 7

#### Frontend (Tess & Mick)

*   [x] Verder aan visualisatie werken (CSS, JavaScript)
*   [x] Implementatie van de profielpagina (Mick)

#### Backend (Kaylee & Christian)

*   [x] MapBox API integreren (voor het tonen van tattoo shops in de buurt, indien relevant) (Kaylee)
*   [x] Index pagina laten werken (resultaten tonen op basis van zoekopdracht) (Kaylee)
*   [x] Functionaliteit ontwikkelen om posts (tattoo ontwerpen) aan te maken (Kaylee)
*   [x] Profiel pagina endpoints maken (Christian)
*   [x] User profile model definiëren (Chistian)

### Week 8

#### Frontend (Tess & Mick)

*   [x] Frontend CSS toevoegen aan nieuwe componenten
*   [x] Testen van de applicatie op verschillende browsers en devices (tess)
*   [ ] Optimaliseren van de performance (Mick)

#### Backend (Kaylee & Christian)

*   [x] Vragenlijst en carousel data koppelen in de backend (Kaylee)
*   [ ] Collectie (tattoo ontwerpen) werkende maken in de backend (CRUD functionaliteiten) (Christian)
*   [x] API documentatie bijwerken (Swagger, Postman) (Kaylee)

### Week 9

#### Frontend (Tess & Mick)

*   [x] Detailpagina's maken en uitwerken (met informatie over de tattoo, shop, etc.) (Tess)
*   [x] Gebruikers feedback verwerken en design aanpassingen maken (Mick)

#### Backend (Kaylee & Christian)

*   [x] Profielfoto upload functionaliteit laten werken (Kaylee)
*   [ ] Code herstellen en optimaliseren

#### Algemeen (Frontend & Backend)

*   [ ] Puntjes op de i zetten (bug fixes, usability improvements)
*   [ ] Video van werkende code maken voor presentatie
*   [ ] Design rationale schrijven (waarom bepaalde keuzes zijn gemaakt)
*   [ ] Deployen van de applicatie


<p align="right"><a href="#inhoudsopgave">Terug naar boven ⬆️</a></p>


## **Fase 1**: Oriënteren
Bepaal welke gebruikersbelangen een rol spelen in dit ontwerpproces en welke technische eisen er aan het prototype worden gesteld vanuit de opdracht.

_Gebruikersbelangen_
* Relevantie en nauwkeurigheid
* gegevensbescherming
* gebruikersvriendelijkheid
* sociale interactie
* platformonafhankelijkheid

_Technische analyse_
* Mobiel eerst -> daarna kijken voor andere mogelijkheden
* Account aanmaken
* Selecteren / Filteren / Sorteren


### Fase 1 _Oriënteren_

_Gebruikersbelangen_

* Gebruiksvriendelijkheid – De website moet intuïtief en eenvoudig te navigeren zijn.
* Betrouwbaarheid – Gebruikers moeten erop kunnen vertrouwen dat hun voorkeuren correct worden opgeslagen en gebruikt.
* Veiligheid & Privacy – Gevoelige gegevens zoals accountinformatie en voorkeuren moeten goed beveiligd worden.
* Personalisatie – Gebruikers moeten relevante matches krijgen op basis van hun voorkeuren.
* Snelheid & Prestaties – Filtering en sortering moeten soepel verlopen zonder lange laadtijden.
* Toegankelijkheid – De website moet toegankelijk zijn voor een breed publiek, inclusief mensen met een beperking.

_Technische eisen_

* Authenticatie & Autorisatie – Implementatie van een veilig inlogsysteem (met HHTPS).
* Databasebeheer - die gebruikersvoorkeuren verwerkt en match-algoritmes uitvoert (mongo.db).
* Filtering & Sortering – Efficiënte queries en indexering in de database voor snelle resultaten (mongo.db).
* Opslag van gebruikersvoorkeuren – In een gestructureerd format zoals JSON in de database of via sessions/local storage 


_Doelgroep_

🎨 **1. Twijfelende beginners**

_Wat vinden ze leuk?_
* Inspiratie opdoen zonder direct een beslissing te hoeven nemen.
* Betekenisvolle of trendy tattoos ontdekken.
* Eenvoudige en laagdrempelige tools om ideeën te verkennen.

_Uitdagingen & wensen_
* Twijfel – Welke stijl, waar op het lichaam, doet het pijn?
* Informatiegebrek – Wat zijn de kosten, hoe lang duurt het genezen

_Functionaliteiten_
* Een tattoo-inspiratie generator op basis van voorkeuren.
* Informatie over betekenissen van tattoos en stijlen.
* Visualisatie-tool om een ontwerp op een lichaamsdeel te bekijken.


🖌️ **2. Tattoo-liefhebbers**

_Wat vinden ze leuk?_
* Nieuwe stijlen en trends ontdekken.
* Unieke en custom ontwerpen vinden.
* Een community waarin ze hun tattoos kunnen delen.

_Uitdagingen & wensen_
* Origineel blijven – Hoe voorkom je dat je tattoo te basic is?
* Combineren van stijlen – Hoe past een nieuwe tattoo bij de bestaande?

_Functionaliteiten_
* Geavanceerde filters op bijvoorbeeld stijl (lineart, mandala, etc.).
* Persoonlijke collecties waar ze hun favoriete tattoos kunnen opslaan.
* Matchen met tattoo-artists die gespecialiseerd zijn in hun favoriete stijl.


🎭 **3. Tattoo-artiesten & shops**

_Wat vinden ze leuk?_
* Hun portfolio tonen aan potentiële klanten.
* Mensen helpen met het kiezen van de juiste tattoo.
* Directe interactie met geïnteresseerde klanten.

_Uitdagingen & wensen_
* Klanten aantrekken, hoe bereik je de klanten via de website?
* Duidelijke communicatie, hoe voorkom je misverstanden over prijzen en afspraken?
* Locaties via de website zichtbaar.

_Functionaliteiten_
* Portfolio-pagina’s waar ze hun werk kunnen tonen.
* Matchsysteem om bij een klantvoorkeur passende artiesten te vinden.
* Boekingfunctie om klanten snel en gemakkelijker aan te trekken.


## **Fase 2**: Conceptualiseren
Alle ideeën + uitleg:
* _Huisdieren + daten_ = Het idee is om dan d.m.v. huisdieren een partner te vinden. Als je huisdieren matchen moet dat met de baasjes ook goed komen. Wij hebben deze alleen uiteindelijk niet gekomen omdat het voornamelijk met de data een ding kon worden aangezien er geen API is met deze specifieke data.
* _Studiepartner matchen_ = Door interesses te volgen en te filteren op studies je perfecte studie date te vinden. Ook deze hebben wij niet gekozen vanwege dezelfde reden dat deze niet makkelijk te koppelen zal zijn met een API en dat vonden wij bij het bepalen van het concept belangrijk.
* _Game matchen_ = Door verschillende onderdelen te selecteren op een nieuwe game komen die je kunt gaan spelen. Dit idee was leuk en zat ook zeker in onze top 3, maar we dachten dat deze wellicht gekozen zou kunnen worden door een ander team en vonden het daarbij iets te voor de hand liggend.
* _Bier/Wijn muziek match_ = Het matchen van muziek d.m.v. jouw smaak in drank. Behalve dat we weinig API konden vinden die hierop aansloten voor alle dranksoorten hadden wij ook het idee dat dit concept te veel ging lijken op een idee wat een ander team al had.
* _Vakantie inspiratie matching_ = Dit idee was wel een leuk idee, maar vonden wij iets te saai om te doen. Er zijn in de huidige maatschappij al een hoop van soortgelijke apps of websites die hierop ingesteld kunnen worden of zijn.
* **Tattoo samenstellen** = Door interesses en voorkeuren een aantal ideeën voorgeschoteld krijgen om zo makkelijker te kunnen bepalen welke tattoo mensen willen zetten. Dit idee hebben we gekozen vanwege orginaliteit. Het is uniek en geeft ons de kans om desondanks de specificering toch veel kanten op te kunnen die ons uitdaging gaan kunnen geven.
* _Game concept_ = Door voorkeuren een concept voor een game samenstellen. Dit leek ons moeilijk en naast de uitdaging in coderen zagen we al dat er niet een directe API is die zich hierop kan aansluiten.
* _Sport achterhalen + mensen ontmoeten_ = Een nieuwe sport ontdekken en in die sport andere mensen ontmoeten met dezelfde interesse in de sport. Deze hebben we niet gekozen omdat deze ons ook saai leek. Hier lagen ook meerendeel van onze interesses of motivatie niet.

Ons gekozen concept is dus Tattoo samenstellen. voor de data API dachten we aan Picsart's AI Tattoo Generator. Pinterest zal ons helpen voor ideeën maar deze website heeft geen aparte API.

Na het bepalen van het concept zijn wij aan de slag gegaan met **job stories**. De volgende job stories zijn een **requirement list** geworden:

## **List of Requirements**

| **List of requirements** | **Methods** |
| :-- | :-- |
| Preview van Tattoo | Could have |
| Eigen font kiezen | Should have |
| Tattoo ideeën opslaan | Must have |
| Kleur en grootte van tattoo aanpassen | Could have |
| Overzicht tattooshops/artiesten | Should have |
| Afbeeldingen voor verduidelijking | Must have |
| Sorteren op prijs | Should have |
| Filters kunnen verwijderen en/of aanpassen | Must have |
| Gerelateerde content verkrijgen| Should have |
| Informatie over symbolen + vertalingen | Should have |
| Op generatie suggesties krijgen | Could have |
| Stijlen en ideeën vergelijken | Won't have |
| Delen met anderen | Could have |

### Logo ontwerp

* Het logo van Inkspire heeft een naald om het tattoeëren te symboliseren maar ook dat er uit die naald iets moois ontstaat. We hebben bij het logo gebruik gemaakt van een "in your face" lettertype. Ik heb ook een aantal variaties uitgeprobeerd zodat ik uit meerdere logo's kon kiezen.

![Image](https://github.com/user-attachments/assets/f47113cc-a375-4ce2-86d3-9036283f0a7e)

<img width="500" alt="Image" src="https://github.com/user-attachments/assets/21cdc4c3-1029-40d7-8542-a93462d2ffe6" />

<img width="1039" alt="Image" src="https://github.com/user-attachments/assets/06e22ed7-4974-4836-a5f5-1da23a820d98"/>

### Gemaakte keuzes
* **Waarom?** Veel tattoo-artists werken met zwarte inkt en gedetailleerde lijnen. Een donkere UI met contrasterende kleuren geeft deze uitstraling goed weer.
* Wij hebben gekozen voor een stijl die dichtbij het tatoeëren staat, maar ook gebruiksvriendelijk voor de gebruiker door contrasterende kleuren te gebruiken en een duidelijk leesbaar font (capslock bij headings en bij bodytekst een wat lichter non capslock font).
* De gekozen stijl is in het geheel een redelijk simpele stijl met geen illustraties omdat de content van de app centraal moet staan. 
* Wij maken gebruik van consistent kleurgebruik waardoor er echt één stijl wordt neergezet.

## Overzicht Schema API's

| API Naam | Functie | Integratie |
| :-- | :-- | :-- |
| **ListJS** | Sorteer en filter systeem | Gebruik in frontend voor interactieve lijsten |
| **Unsplash API** | Data voor afbeeldingen, waaronder tattoo's | Gebruik `unsplash.node.api` voor toegang tot Pinterest data |
| **OpenStreetMap** | Lijst van tattoo shops | Gebruik de Overpass API van GitHub voor tattoo shops |
| **Augmented Reality (AR) API** | Preview van tattoo op lichaam | Gebruik een AR-bibliotheek zoals AR.js of A-Frame |


<p align="right"><a href="#inhoudsopgave">Terug naar boven ⬆️</a></p>


## Feedback
<!--Hier alle feedback momenten weergeven.-->

### **Feedback moment 1:**
Tijdens het eerste feedback moment hebben wij voornamelijk veel van ons concept en progressie uitgelegd. We hadden geen vragen die wij niet al beantwoord hebben gekregen in de les.

### **Feedback Thinking Aloud:**
Wij wilde een evaluatie ronde doen in de klas om zo makkelijk de laatste aanpassingen te maken en daardoor onze uiteindelijke prototype te kunnen verbeteren voor de deadline. Wij gebruiken de **Thinking Aloud** methode van CMDMethodes. De volgende vragen hebben we gesteld bij deze methode:

#### Vooraf Vragen:
1. Als je bij de eerste pagina komt, waar denk je dat de website voor bedoeld is?
2. Wat vind je van de achtergrond van het scherm?

#### Globale Vragen:
1. Waar kun je filteren en sorteren? 
2. Waar denk je dat je een detailpagina van een plaatje kunt vinden?
3. Waar moet je heen om plaatjes te laten zien voor jouw voorkeuren?
4. Hoe kun je je eigen posten?
5. Waar kun je de gebruikersgegevens van je profiel aanpassen?
6. Is de knop hiervan duidelijk genoeg?
7. Waar kun je je profielfoto wijzigen denk je?


#### Vragen na de test:
1. Wat vind je van de positie van de zoekbalk, filter en sorteren?
2. Wat vind je van de grootte van de zoekbalk?
3. Wil je meer visuele feedback over waar de detailpagina is?
4. Is de plek waar  wijzigen van je profielfoto duidelijk genoeg?


De eerste stap is orienteren van de app. Daarbij laten we de testpersoon zelf ondervinden wat er te doen is op de app. In dit stadia is het ook van belang om zoveel mogelijk errors te vinden zodat wij weten wat we nog moeten verbeteren aan de technische kant.

Vervolgens vragen wij een aantal globale vragen om er zo achter te komen of onze flow duidelijk is en of mensen hun weg binnen de app kunnen vinden.

Na de test hebben we de vervolg vragen om extra te kijken of de gebruiker qua design ook mee eens is of eventuele tips hiervoor heeft.

### resultaten:
**Testpersoon 1 (Team 4, Verah):**
vooraf: Iets met tattoo's. Voor het zoeken van een tattoo artiest. Zelf kan kiezen wat voor design je wilt. Achtergrond is leuk, maar het contrast van de knoppen mag wat duidelijker of de achtergrond wat donkerder.

Tijdens: Ze heeft in kunnen loggen via registreren. Sorteren en filteren is duidelijk. Als ze een detailpagina van een afbeelding wilt zien is dit ook meteen duidelijk dat je op de afbeelding kan klikken. Jouw voorkeur kan je vinden door de vragenlijst inderdaad in te vullen. De button krijgt bij haar de aandacht en de tekst die erboven staat is daarmee meer weggevallen. Zie alle is te veel van het goeie (is vaag wat het doet). Is niet duidelijk of de vragenlijst los is van de rest of juist bij elkaar hoort. Scheidt daarom ook meer de lijst met afbeelding van de vragenlijst + carousel. Toevoegen van post is duidelijk en weinig op aan te merken. Profiel knop is duidelijk en meteen goeie navigatie. De wijzig knop is duidelijk en wordt ook meteen gebruikt. Iets groter of duidelijker mag wel, maar in eerste optiek kwam ze er al achter. Onderlijning weghalen omdat dit onduidelijkheid heeft en eventueel rechtsboven aangeven zodat dit meer gebruikersvriendelijk zal worden. De knop wordt pas oranje als je dingen gaat aanpassen. Profielfoto wijzigen is duidelijk, maar de hover moet anders aangegeven worden. Maak het consistent.

Achteraf: Filteroptie naast de zoekbalk en misschien de belangrijkste filteroptie bovenaan zetten. Goeie plaatsing van de filteroptie. Filter zoekbalk naast elkaar en eventueel sorteren er wel onder plaatsen. Een beetje als Pinterest er doorheen gaan vind ze leuk en spreekt haar aan.


**Testpersoon 2 (team 5):**
vooraf: De website is bedoeld voor tattoo en inkt (logo) lijkt mij daaraan denken. Mooie achtergrond, maar de knoppen zijn qua contrast niet helemaal verantwoordt. Alle fouten binnen de registreren zijn voor gekomen en hebben de gebruiker geholpen met het aanmelden.

Tijdens: De filteroptie werkt naar toebehoren en is duidelijk. De vragenlijst is duidelijk en heeft meteen de aandacht van de gebruiker. De toevoeg optie is duidelijk en wordt meteen aangeklikt. Profiel wijzigen is duidelijk. De knop is daar ook makkelijk te lezen. De profielfoto wijzigen gaat ook naar toebehoren. Dit is ook hoe wij het in gedachte hadden.

Achteraf: De searchbar en de filter en sorteer optie is goed met de margin gegaan, maar het omwisselen van de search en de vragenlijst is wel fijn voor de duidelijkheid. Een tip is om de searchbar fast te maken aan de bovenkant als je verder naar beneden komt. De knoppen zijn makkelijk te vinden binnen de app. Is voor haar niet storend. Een aantal tips over de hover state om afbeeldingen visueel klik baar te laten lijken met bij hover de afbeelding iets groter te maken of iets in de kleur te veranderen, maar voor mobiel vindt ze het ook moeilijk. Zoals het proiel staat ziet het er goed uit en zijn er geen extra toevoegingen.

## Algemene resultaten om aan te passen:
Website uitstraling:
1. Verbeter het contrast van de knoppen of maak de achtergrond donkerder.

Sorteren, filteren en vragenlijst:
1. Maak duidelijk dat de vragenlijst geen onderdeel is van de rest en scheid deze visueel van andere elementen zoals afbeeldingen en carousels.
2. Plaats de belangrijkste filteropties bovenaan en maak ze zichtbaar naast de zoekbalk.

Navigatie en knoppen:
1. Vergroot of maak belangrijke knoppen zoals "Wijzig" duidelijker.
2. Verwijder onderlijning bij knoppen om verwarring te voorkomen.
3. Geef hover states een consistente uitstraling, bijvoorbeeld door kleurveranderingen of vergroting bij afbeeldingen.

Post toevoegen:
1. Zorg dat deze functie intuïtief blijft, zoals aangegeven door beide testpersonen.

Filter- en zoekfunctionaliteit:
1. Maak de zoekbalk sticky (vast aan de bovenkant) wanneer gebruikers naar beneden scrollen.


<p align="right"><a href="#inhoudsopgave">Terug naar boven ⬆️</a></p>


## Toekomstige Functionaliteiten

In dit kopje beschrijven we de functionaliteiten die we graag aan de website hadden willen toevoegen als we meer tijd hadden gehad. Deze ideeën zijn gericht op het verbeteren van de gebruikerservaring, het uitbreiden van de mogelijkheden en het verhogen van de innovatie binnen het project.

### AR API Integratie
- **Doel**: Het mogelijk maken voor gebruikers om tattoos in real-time op hun huid te visualiseren met behulp van Augmented Reality (AR).
- **Beschrijving**:
  - Gebruikers kunnen een tattoo-ontwerp kiezen of uploaden en dit via hun camera op hun lichaam projecteren.
  - Dit biedt een interactieve en meeslepende ervaring, vergelijkbaar met apps zoals InkHunter.
- **Technologieën**:
  - Frameworks zoals A-Frame, ARCore (voor Android), of ARKit (voor iOS) kunnen worden gebruikt voor implementatie.
  - WebXR kan worden ingezet om AR direct in de browser te ondersteunen.
- **Voordelen**:
  - Gebruikers kunnen beter beslissen over hun tattoo-keuze.
  - Het verhoogt de betrokkenheid en innovatie van de website.

### Volledig Responsive Ontwerp
- **Doel**: De website volledig optimaliseren voor alle apparaten, inclusief desktops, tablets en smartphones.
- **Beschrijving**:
  - Gebruik maken van CSS-frameworks zoals Bootstrap of Tailwind CSS om een responsief ontwerp te garanderen.
  - Testen op verschillende schermformaten en resoluties om consistentie te waarborgen.
- **Voordelen**:
  - Een naadloze ervaring voor gebruikers op elk apparaat.
  - Toegankelijkheid vergroten voor een breder publiek.

### Geavanceerde Zoekfunctionaliteit
- **Doel**: Het zoeken naar tattoos en artiesten verbeteren door geavanceerde filters toe te voegen.
- **Beschrijving**:
  - Filters voor stijlen, kleuren, grootte, locatie en artiesten.
  - Een zoekbalk met real-time suggesties gebaseerd op ingevoerde trefwoorden.
- **Voordelen**:
  - Snellere en meer gepersonaliseerde zoekresultaten voor gebruikers.

### Gebruikersprofielen met Aanbevelingen
- **Doel**: Gebruikers een gepersonaliseerde ervaring bieden door voorkeuren en interesses op te slaan.
- **Beschrijving**:
  - Profielen waarin gebruikers hun favoriete ontwerpen kunnen opslaan.
  - Aanbevelingen genereren op basis van eerdere interacties en voorkeuren.
- **Voordelen**:
  - Verhoogde personalisatie en betrokkenheid.

### Social Sharing Functionaliteit
- **Doel**: Gebruikers in staat stellen om ontwerpen of AR-previews te delen met vrienden via sociale media.
- **Beschrijving**:
  - Integratie van deelknoppen voor platforms zoals Instagram, Facebook en Twitter.
  - Mogelijkheid om AR-previews als afbeeldingen of video's te exporteren.
- **Voordelen**:
  - Meer zichtbaarheid voor de website via sociale netwerken.

### Beveiliging en Privacy Verbeteringen
- **Doel**: De veiligheid van gebruikersgegevens waarborgen.
- **Beschrijving**:
  - Twee-factor-authenticatie (2FA) toevoegen aan het inlogproces.
  - Encryptie toepassen op gevoelige gegevens zoals wachtwoorden en voorkeuren.
- **Voordelen**:
  - Gebruikersvertrouwen vergroten door verbeterde beveiliging.

<p align="right"><a href="#home">Terug naar boven ⬆️</a></p>
