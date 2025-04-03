# 2 Oriënteren en conceptualiseren

## Fase 2 _Jobstories_

1. **Tattoo inspiratie generator** - Wanneer ik een tattoo overweeg, wil ik een gepersonaliseerde lijst met ontwerpen op basis van mijn voorkeuren, zodat ik makkelijker een keuze kan maken.

2. **Visualisatie tool** - Wanneer ik een tattoo ontwerp leuk vind, wil ik kunnen zien hoe het er op mijn lichaam uitziet, zodat ik beter kan inschatten of het bij mij past.

3. **Opslaan in favorietenlijst** - Wanneer ik een interessant tattoo-ontwerp tegenkom, wil ik het kunnen opslaan in mijn favorieten, zodat ik het later makkelijk kan terugvinden.

4. **Filters op stijl** - Wanneer ik een tattoo zoek, wil ik kunnen filteren op stijlen en betekenissen, zodat ik een ontwerp vind dat echt bij mij past.

5. **Klanten kunnen matchen** - Wanneer een gebruiker een tattoo-stijl kiest die overeenkomt met mijn werk, wil ik dat mijn profiel wordt aanbevolen, zodat ik meer relevante klanten krijg.

## Fase 2 _Wireframes_

* Ik heb een aantal lo-fi wireframes gemaakt in Figma die ik vrijdag ga voorstellen:
![Image](https://github.com/user-attachments/assets/834aa2d5-a07b-46be-bee6-277b4def81f1)

* Ik heb een aantal wireframes toegevoegd, onze feedback was het kunnen laten zien van mensen hun tattoo's in de vorm van een post. Hier heb ik uiteindelijk 6 wireframes voor gemaakt. Je kunt artiesten taggen, maar ook tags toevoegen zodat die toepasbaar zijn voor de gebruiker.
![Image](https://github.com/user-attachments/assets/cb371d51-a63b-40d5-8a79-7ea5906b3d9d)

### Oefening over _list.js_

* Ik heb de oefening voor het filteren van zoekfuncties gedaan, dit is een erg handige en makkelijke manier om zoekresultaten te filteren. We kunnen dit gebruiken voor het taggen van verschillende artiesten en het toevoegen van tags bij tatoos op een post.
<img width="1680" alt="Image" src="https://github.com/user-attachments/assets/74d3af92-6f20-41c8-986d-9769960aca24"/>

### Oplossingen product 
* Filteren en sorteren op stijl om iemand naar zijn/haar favoriete stijlen te laten zoeken
* Opslaan in favorieten zodat je tattoo inspiratie kunt bewaren
* 

## Fase 2 _Visualisatie_

### Moodboard

* Voordat we een visuele identiteit konden creëren heb ik eerst gekeken naar inspirerende visuals van andere mensen. Dit heb ik uiteindelijk in één moodboard verwerkt. Zo willen we gebruik maken van capslock headers en donkere achtergronden met daarop lichte opvallende kleuren op het zwart voor extra contrast en dus bevorderen van de leesbaarheid. 

![Image](https://github.com/user-attachments/assets/5af85680-bbcf-4431-a5c1-448d71043fcc)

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

* Vragen voor feedbacksessie

* Is het visuele onderzoek voldoende of moet er extra onderbouwing komen?
* Hoe koppel je partials aan elkaar? index.ejs?

# 3. prototypen

### Navigatie
* Als eerst ben ik bezig geweest met de navigatie maken. Met als reden dat dit op zo'n beetje elke pagina terugkomt. Hier heb ik een partial voor gemaakt om het makkelijk te implementeren in de andere pagina's. Omdat onze navigatie onderaan staat moet deze in de footer worden geplaatst.

![Image](https://github.com/user-attachments/assets/461bf40e-34b3-43e2-b3ab-918b9ded2d43)

**Gemaakte keuzes**
* Icons en tekst houden voor duidelijkheid
* Position: sticky om de navigatie op z'n plek te houden
* Hover effect bij het hoveren van icons en tekst (selected laten zitten ivm tijd)

### Carousel 
* Ik heb een carousel ingebouwd voor de homepage, dit moet door de API van Unsplash unieke ideeën van tattoo's inladen. Ik heb via het lesmateriaal een carousel van swiper toegevoegd die ik kon implementeren met een module. 


**Gemaakte keuzes**
* Makkelijk implementeerbaar en werkt goed op mobiel
* Gebruiksvriendelijkheid door navigatie (bolletjes)

![Image](https://github.com/user-attachments/assets/ac7ad0c1-a977-4b65-a444-529f5a5d1d0e)


### Filter
De feature voor het filteren was een lastige, maar met behulp van perplexity.ai heb ik het werkend gekregen. In het ontwerp ging het filter niet volledig over de pagina dus heb ik in de javascript code de breedte veranderd naar niet de gehele pagina. Ik heb ervoor gekozen een kleine animatie toe te voegen door in de CSS een transition te plaatsen waardoor de sidetab iets "smooter" verschijnt. Ik heb ook de checkboxes in onze stijl gedaan (oranje kleur gegeven) Ik heb er bewust voor gekozen om niet helemaal zelf een checkbox te maken om tijd te besparen.

**Gemaakte keuzes**
* Checkbox standaard houden (behalve kleur)
* Filter button onder zoekbalk (in plaats van naast)
* Transition toegevoegd voor esthetische doeleinden

![Image](https://github.com/user-attachments/assets/b8d736a7-892b-44c5-bdb6-082f563536c7)
![Image](https://github.com/user-attachments/assets/01420864-5d50-472c-ab43-9d8cfb807a72)
![Image](https://github.com/user-attachments/assets/1372d5f1-459c-434d-a60d-a3d009333338)

### Sorteren
Vervolgens heb ik de sorteer feature gemaakt met simpele div's en een button in de ejs. en deze te stijlen tot een dropdownmenu. Eerst heb ik op MDN gekeken en daar kreeg ik de optie om een select tag in de html te doen, alleen dit kwam niet lekker uit op een mobiel formaat (het dropdown menu werd erg klein) dus heb ik dit maar niet gedaan. Ik heb met behulp van perplexity.ai javascript toegevoegd waardoor je als je pas op het dropdownmenu klikt je de opties te zien krijgt. Wanneer je op de optie klikt die al geselecteerd is ga je weer terug naar de normale pagina. In de css heb ik gebruik gemaakt van position: relative -en absolute om het menu in -en uitgeklapt op dezelfde plek te houden. Uiteindelijk heb ik toch gekozen voor select omdat dit de meest semantische manier is en zo kan javascript dit beter begrijpen.

**Gemaakte keuzes**
* Sorteren staat samen met filteren onder de zoekbalkfunctie
* Select gebruikt voor semantische html

![Image](https://github.com/user-attachments/assets/2acaa32c-40b4-4457-a367-b52468d1f8a2)

![Image](https://github.com/user-attachments/assets/1408ae3b-63c6-4003-9512-972892fc79d2)

![Image](https://github.com/user-attachments/assets/9ea82b10-2ea9-4fc1-b45d-6a306f3f98f1)

### Planning voor komende week
* Registreer en login pagina stylen
* Registreren artiesten 
* Profiel  

### forms begin, login en registreer pagina
Ik heb de beginpagina gestyled maar ik kwam hierbij tegen het punt dat de a href erg klein was om het in te drukken. Dit heb ik met padding groter gemaakt zodat de :focus ook even groot is als de button om te zorgen dat de gebruiker de knop makkelijker kan gebruiken. Uiteindelijk heb ik ervoor gekozen geen <button> te gebruiken omdat dit alleen maar een onnodig is en een ahref beter voor een focus state werkt. Ik heb uiteindelijk ook de forms wat semantischer neergezet zoals een heading, main en footer neerzetten.

**Gemaakte keuzes** 
* Button vervangen door enkel <a href>
* Semantisch toevoegen van de heading en main
* Div's toegevoegd om de de form en buttons onder elkaar te kunnen krijgen

![image](https://github.com/user-attachments/assets/28ae0b3a-ced2-4bd6-8c0f-8554a5de5db0)
![image](https://github.com/user-attachments/assets/26142bc0-f94c-49da-a845-1de30fd62777)
![image](https://github.com/user-attachments/assets/d7da661c-c0a5-46cf-8d0c-8476d48baefe)
![Image](https://github.com/user-attachments/assets/34db1bc1-342c-4887-aae2-d3efbe65711b)
![Image](https://github.com/user-attachments/assets/34db1bc1-342c-4887-aae2-d3efbe65711b)


### Artiestenlijst
Ik heb voor het maken van een lijst met artiesten een ul en li gebruikt, dit is semantisch de beste keuze omdat het letterlijk een lijst met gebruikers is. Artiesten kunnen ook een foto toevoegen, er wordt dus de naam en een foto van de tattoo artiest gegeven.

**Gemaakte keuzes**
* ul en li gebruikt voor logische lijst met artiesten
* Image bij profiel kunnen toevoegen
* Horizontaal scrollen

![Image](https://github.com/user-attachments/assets/b87631ae-4600-4a9e-8312-0549af37ad59)
![Image](https://github.com/user-attachments/assets/af431d79-8cab-4458-b057-cc2bfc2fbf05)

### Navigatie geselecteerd
Ik heb een animatie in de navigatie toegevoegd om te laten zien welke plek de gebruiker is in de app, zo wordt het icon een andere kleur waar je bent in de app. Dit wilde ik eerst met een filter doen maar uiteindelijk met een display none en block andere icons getoond

**Gemaakte keuzes**
* css filter was een andere kleur
* Gebruik gemaakt van 2 icons met display none en block

![Image](https://github.com/user-attachments/assets/8cc06a83-ffdd-48da-b18d-25646bd1e133)
![Image](https://github.com/user-attachments/assets/97904e95-68bc-4802-a89d-73d48bcf6fb6)
![Image](https://github.com/user-attachments/assets/3563aa45-1059-45b5-8021-8bc8a5f2ce75)
![Image](https://github.com/user-attachments/assets/541c2036-db16-4454-b447-ac1d9957ffa9)

### Profielfoto aanpassen (frontend)
Ik heb een aantal divs gebruikt voor het maken van een avatar, waar je uiteindelijk aan de onderkant van het scherm je je camera kunt doen of een plaatje moet kunnen toevoegen. Dit menu wordt opengeklapt als je op de profielfoto klikt met een after state. Dit is voor de gebruiksvriendelijkheid.

**Gemaakte keuzes**
* Geen extra aanduiding dat je op profielfoto moet klikken om te wijzigen (intuïtief genoeg voor gebruikers).
* In javascript gebruik gemaakt van een function click
* Gebruik gemaakt van een :after met de tekst wijzig profielfoto.
* Kleine animatie met keyframes voor het menu

![Image](https://github.com/user-attachments/assets/26723645-1374-4e5b-97d4-6a1b94ca43b0)
![Image](https://github.com/user-attachments/assets/308bebda-40cc-46f5-927d-7bdc9fd9b15e)

![Image](https://github.com/user-attachments/assets/fa585c85-99aa-4f7f-a383-92a5232c2b46)

![Image](https://github.com/user-attachments/assets/97d2b8c4-1c90-40c5-9c39-63b0ba717e16)

### Gebruikersgegevens (frontend)
Ik heb een opzet gemaakt om de opgeslagen gegevens van de gebruiker te kunnen wijzigen. Zo heb ik met de knop "wijzig gegevens" gezorgd dat de invoervelden en de opslaan knop weer enabled zijn waardoor je de gegevens kunt wijzigen.

**Gemaakte keuzes**
* Gegevens en knop in zero state nog disabled
* Disabled button toegevoegd

![Image](https://github.com/user-attachments/assets/5d6465e2-7b24-4ce6-b920-c52a6e12d400)
![Image](https://github.com/user-attachments/assets/72e490a9-f93d-45ac-844d-dbb0d47f7b7a)
![Image](https://github.com/user-attachments/assets/71fe4966-7725-4f9e-b56c-46dbc83864ea)
![Image](https://github.com/user-attachments/assets/c0e36778-82e1-4a0c-a158-0f39cc69d32b)

### Styling website en UX (op mobiel formaat)
Ik ben bezig geweest met de opmaak van de postpage door het gebruik van flexbox en gebruik van font-weight. Ik heb ook op mobiel gekeken hoe dingen eruit zien en kwam erachter dat de labels bij de input best wel dik zijn in vergelijking met de tekstvelden. Dit heb ik aangepast. Ik kwam erachter wanneer je op mobiel op een tekstveld klikt hij heel irritant gaat inzoomen. Dit heb ik gefixt met 1 regel code in de head.

**Gemaakte keuzes**
* Flexbox gebruikt voor postform
* Font-weight aangepast bij tekstvelden
* Zoomfunctie uitstaan 

![Image](https://github.com/user-attachments/assets/e390520b-8f0d-43a3-994f-fe4b59cfcbdb)

![Image](https://github.com/user-attachments/assets/ceba7fa8-6c50-465f-9ded-73b0ca025ff3)
![Image](https://github.com/user-attachments/assets/8acb67f1-5862-4d27-b282-1fe1b341c4f3)

### Collection en -posttab 
Je kunt foto's opslaan in je collectie, en je moet je eigen posts kunnen terugzien. Hier is de keuze gevallen om 2 tabs te gebruiken binnen de pagina. Zo kun je makkelijk switchen tussen je collectie en posts. 

**Gemaakte keuzes**
* Navigatie bovenin (zo wordt hoofdnavigatie niet gehinderd)
* Rest van de pagina is de content
* Selected state voor consistentie van app

![Image](https://github.com/user-attachments/assets/5b80e6cd-3767-4a0d-907f-ea0a96559d06)
![Image](https://github.com/user-attachments/assets/92bab2a6-3d5e-45f9-941c-3b9b0cfa9a98)

** Reflectie ** 
Doordat bijvoorbeeld de navigatie wel tekst onder het icoon heeft heb ik besloten om uiteindelijk dit ook toe te passen om consistentie te creëren binnen de app.

<img width="378" alt="Image" src="https://github.com/user-attachments/assets/9130b6aa-c081-4162-88ce-2e22f8cbc3bc" />

# 4. Evalueren

### Usertest met klasgenoten
Uit de usertests kwam vooral naar voren dat de logica van de indexpagina niet helemaal klopte. De zoekbalk, filter en -sorteerfunctie stonden verkeerd gepositioneerd. De vragenlijst carousel met voorkeuren heb ik uiteindelijk naar boven geschoven om de rest wat bij elkaar hoorde onder elkaar te hebben. Ook vond 1 van de gebruikers dat we de filter -en zoekbalkfunctie naast elkaar moesten zetten. 

Andere feedback was dat de secundaire knoppen in het beginscherm niet goed leesbaar waren dus heb ik ze een fill meegegeven om de tekst beter zichtbaar te hebben, om consistentie te houden heb ik dat ook bij de rest van de secundaire buttons gedaan. Ten slotte was de wijzig gegevens knop iets te klein en leek meer op een link dan een knop. Dit heb ik op een knop laten lijken

**Verwerkte feedback**
* Hiërarchisch volgorde van foto's en filter, zoekbalk etc.
* Knoppen beter leesbaar gemaakt
* Consistentie secundaire knoppen
* Knop meer op knop laten lijken ipv links

![Image](https://github.com/user-attachments/assets/a80767b5-601d-4896-a5f3-8d42cb77a6c1)
![Image](https://github.com/user-attachments/assets/5d7166bf-0a58-4caa-9906-4aea4883d70f)

![Image](https://github.com/user-attachments/assets/88c4c8d8-b0ce-4528-bd20-d009d79d7ae2)

# 5 Samen ontwerpen

### Feedback op teamrol
Ik had feedback gevraagd aan de groep op het gebied van de lay-out van de website. Ik kreeg terug dat ik ook wel eens de app kan testen op mijn eigen mobiel in plaats van alleen via element inspecteren. Kaylee had dit bijvoorbeeld al geprobeerd en kwam erachter dat sommige content maar half te zien was door de fixed position van de navigatie. 

Ik ben vervolgens gaan kijken op mijn eigen mobiel en zag dat er inderdaad voor kleinere formaat mobiel sommige content niet zichtbaar was. Ik heb dit opgelost door de main een margin-bottom te geven net zo hoog als de hoogte van de navigatiebar.

Verder kwam ik erachter dat bij het aantikken van een formulier de pagina volledig inzoomt, elke keer dat je op een invoerveld klikt. Dit heb ik gefixt door code toe te voegen aan de head. Ook heb ik de navigatie items iets naar boven gesschoven zodat je er geen hinder is van de applebar onderaan het scherm.

![Image](https://github.com/user-attachments/assets/5d4f143b-c080-41b6-a564-384970c20089)
![Image](https://github.com/user-attachments/assets/ee039baf-3327-4dd2-8ab8-8eae63272834)

### Variabele titels (hulp vragen)
Om een head.ejs compleet te maken moest ik variabele titels kunnen toevoegen. Dit heb ik met dynamische titels gedaan in de head.ejs en door in de res.render een page title te zetten is het gelukt. Uiteindelijk ben ik iets verder gegaan door een config bestand te maken en een middelware toe te voegen die de naam van de url pakt. Zo heb ik in een config.js bestand de namen van de url gezet. Dit werkte alleen niet, dus ben ik uiteindelijk voor de manier gegaan om het los in de res.render te zetten. Ik heb hierbij hulp gevraagd aan de docent, en ook aan teamgenoten die zeiden hoe het werkte.

**Gemaakte keuzes**
* Config bestand laten zitten en per pagina routing een pageTitle toegevoegd

![Image](https://github.com/user-attachments/assets/dbf24595-b6aa-49e6-a8b5-66c6564d22f6)
![Image](https://github.com/user-attachments/assets/e6ab518d-8d90-40f0-9a06-8e89423f1e20)

