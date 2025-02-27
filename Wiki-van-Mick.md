# Oriënteren en conceptualiseren

## Fase 1 _Oriënteren_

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

## Fase 2 _conceptualiseren_

**Alle ideeën**

* **Huisdier-daten** - Het idee is om dan d.m.v. huisdieren een partner te vinden. Als je huisdieren matchen moet dat met de baasjes ook goed komen. Wij hebben deze alleen uiteindelijk niet gekozen omdat hier geen specifieke API voor is.

* **Studiepartner matchen** - Door interesses te volgen en te filteren op studies je perfecte studie date te vinden. Ook deze hebben wij niet gekozen vanwege dezelfde reden dat deze niet makkelijk te koppelen zal zijn met een API en dat vonden wij bij het bepalen van het concept belangrijk.

* **Game matchen** - Door verschillende onderdelen te selecteren op een nieuwe game komen die je kunt gaan spelen. Dit idee was leuk en zat ook zeker in onze top 3, maar we dachten dat deze wellicht gekozen zou kunnen worden door een ander team en vonden het daarbij iets te voor de hand liggend.

* **Bier/Wijn muziek match** - Het matchen van muziek d.m.v. jouw smaak in drank. Behalve dat we weinig API konden vinden die hierop aansloten voor alle dranksoorten hadden wij ook het idee dat dit concept te veel ging lijken op een idee wat een ander team al had.

* **Vakantie inspiratie matching** - Dit idee was wel een leuk idee, maar vonden wij iets te saai om te doen. Er zijn in de huidige maatschappij al een hoop van soortgelijke apps of websites die hierop ingesteld kunnen worden of zijn, wel zijn hier API's voor te vinden.

* **Tattoo samenstellen** - Door interesses en voorkeuren een aantal ideeën voorgeschoteld krijgen om zo makkelijker te kunnen bepalen welke tattoo mensen willen zetten. Dit idee hebben we gekozen vanwege de originaliteit.

* **Game concept** - Door voorkeuren een concept voor een game samenstellen. Dit leek ons moeilijk en naast de uitdaging in coderen zagen we al dat er niet een directe API is die zich hierop kan aansluiten.

* **Jouw sport ontdekken** - Een nieuwe sport ontdekken en in die sport andere mensen ontmoeten met dezelfde interesse in de sport. Deze hebben we niet gekozen omdat deze ons ook saai leek.

**Gekozen concept**

* Ons gekozen concept is dus Tattoo samenstellen. voor de data API dachten we aan Picsart's AI Tattoo Generator. Pinterest zal ons helpen voor ideeën maar deze website heeft geen aparte API.

## Fase 2 _Doelgroep_

🎨 **1. Twijfelende beginners**

**Wat vinden ze leuk?**

* Inspiratie opdoen zonder direct een beslissing te hoeven nemen.
* Betekenisvolle of trendy tattoos ontdekken.
* Eenvoudige en laagdrempelige tools om ideeën te verkennen.

**Uitdagingen & wensen**

* Twijfel – Welke stijl, waar op het lichaam, doet het pijn?
* Informatiegebrek – Wat zijn de kosten, hoe lang duurt het genezen

**Functionaliteiten**

* Een tattoo-inspiratie generator op basis van voorkeuren.
* Informatie over betekenissen van tattoos en stijlen.
* Visualisatie-tool om een ontwerp op een lichaamsdeel te bekijken.

🖌️ **2. Tattoo-liefhebbers**

**Wat vinden ze leuk?**

* Nieuwe stijlen en trends ontdekken.
* Unieke en custom ontwerpen vinden.
* Een community waarin ze hun tattoos kunnen delen.

**Uitdagingen & wensen**

* Origineel blijven – Hoe voorkom je dat je tattoo te basic is?
* Combineren van stijlen – Hoe past een nieuwe tattoo bij de bestaande?

**Functionaliteiten**

* Geavanceerde filters op bijvoorbeeld stijl (lineart, mandala, etc.).
* Persoonlijke collecties waar ze hun favoriete tattoos kunnen opslaan.
* Matchen met tattoo-artists die gespecialiseerd zijn in hun favoriete stijl.


🎭 **3. Tattoo-artists & shops**

**Wat vinden ze leuk?**

* Hun portfolio tonen aan potentiële klanten.
* Mensen helpen met het kiezen van de juiste tattoo.
* Directe interactie met geïnteresseerde klanten.

**Uitdagingen & wensen**

* Klanten aantrekken, hoe bereik je de klanten via de website?
* Duidelijke communicatie, hoe voorkom je misverstanden over prijzen en afspraken?
* Locaties via de website zichtbaar.

**Functionaliteiten**

* Portfolio-pagina’s waar ze hun werk kunnen tonen.
* Matchsysteem om bij een klantvoorkeur passende artiesten te vinden.
* Boekingfunctie om klanten snel en gemakkelijker aan te trekken.

## Fase 2 _Jobstories_

1. **Tattoo inspiratie generator** - Wanneer ik een tattoo overweeg, wil ik een gepersonaliseerde lijst met ontwerpen op basis van mijn voorkeuren, zodat ik makkelijker een keuze kan maken.

2. **Visualisatie tool** - Wanneer ik een tattoo ontwerp leuk vind, wil ik kunnen zien hoe het er op mijn lichaam uitziet, zodat ik beter kan inschatten of het bij mij past.

3. **Opslaan in favorietenlijst** - Wanneer ik een interessant tattoo-ontwerp tegenkom, wil ik het kunnen opslaan in mijn favorieten, zodat ik het later makkelijk kan terugvinden.

4. **Filters op stijl** - Wanneer ik een tattoo zoek, wil ik kunnen filteren op stijlen en betekenissen, zodat ik een ontwerp vind dat echt bij mij past.

5. **Klanten kunnen matchen** - Wanneer een gebruiker een tattoo-stijl kiest die overeenkomt met mijn werk, wil ik dat mijn profiel wordt aanbevolen, zodat ik meer relevante klanten krijg.

## Fase 2 _Wireframes_

* Ik heb een aantal lo-fi wireframes gemaakt in Figma die ik vrijdag ga voorstellen:
![Image](https://github.com/user-attachments/assets/834aa2d5-a07b-46be-bee6-277b4def81f1)

Feedbackvraag - is dit haalbaar? Hoe voeg je standaard camerasystemen toe tot een app?