# wiki Christian

Week 3
deze week ben ik bezig geweest met het maken van job stories voor ons idee. omdat ik zelf tattoos heb denk ik dat mijn inbreng zeker van belang kan zijn omdat ik binnen onze doelgroep val. bij het bedenken van de job stories dacht ik vooral aan hoe ik het zelf zou willen. 


## Job stories Christian
1. Wanneer ik een tattoo selecteer wil ik deze kunnen sturen naar anderen, zodat ik het kan delen met vrienden. 
2. Wanneer ik bij mijn profiel kijk wil ik al mijn opgeslagen tattoos zien, zodat ik in 1 oogopslag alles zie wat ik heb geliked. 
3. Wanneer ik een tattoo selecteer wil ik een mapje maken waarin ik soort gelijke tattoos stop, zodat ik mijn verschillende ideeën of smaken kan ordenen. 
4. Wanneer ik een tattoo selecteer met tekst wil ik een optie om dit te vertalen, zodat ik zeker weet wat er staat.  
5. Wanneer ik filter wil ik eenvoudig mijn filters uit kunnen zetten, zodat ik niet hoef te zoeken tussen de filter opties.  

![image](https://github.com/user-attachments/assets/a8a0dac6-5a2e-410d-853f-d2c9024b8c46)


ik heb deze week een mongodb database aangemaakt voor ons project en iedereen hieraan toegevoed. zodat we allemaal bij de verzamelde data kunnen. 
ik heb de database toegevoegd in de serer.js en getest. ik heb de belangrijk gegevens als de URI in een .env bestand gezet.

mongodb toegevoegd

- .env file aangemaakt
- mongodb database aangemaakt

![image](https://github.com/user-attachments/assets/957cc2f8-de47-46a8-83ab-ff652c6fa64b)
![image](https://github.com/user-attachments/assets/bdb2fda8-87d5-40e7-b7c9-3e4c95fa707c)



## Week 4
ik heb een log in paigna gemaakt met een form en deze geconnect met de database. de gebruiker krijgt alleen het volgende scherm als het emailadres en  encrypte wachtwoord overeen komt met het wachtwoord wat opgeslagen is in de database. als het klopt komt de gebruiker op klaar.ejs.
![image](https://github.com/user-attachments/assets/290d2ce3-8819-4b64-85d4-83df61f00726)

code om inloggen mogelijk te maken
![image](https://github.com/user-attachments/assets/0cf1b9d3-7d91-4134-9830-56f0fb3d7d79)

welkom pagina aangemaakt
![image](https://github.com/user-attachments/assets/bf129de6-c673-4a04-9ace-76d8cad5cef0)


onderzoek naar Apple Sign In voor onze app. 
voordelen 
- Privacyvriendelijk – Apple deelt minder persoonlijke gegevens dan andere inlogmethoden. Gebruikers kunnen zelfs hun e-mailadres verbergen.

- Eenvoudige gebruikerservaring – Inloggen met Face ID of Touch ID maakt het snel en veilig.

- Verplicht voor iOS-apps met andere sociale logins – Als je Google of Facebook-login aanbiedt in een iOS-app, vereist Apple dat je ook "Sign in with Apple" ondersteunt.

- Sterke beveiliging – Gebruikt JWT (JSON Web Token) en OAuth 2.0 voor veilige authenticatie.

- Werkt cross-platform – Niet alleen voor iOS-apps, maar ook voor web-apps met de JavaScript SDK

nadelen
- Beperkt tot Apple-gebruikers – Werkt alleen voor gebruikers met een Apple ID. Als je een breed publiek wilt bedienen, heb je andere inlogopties nodig (bijv. Google, Facebook, e-mail).

- E-mailafscherming kan lastig zijn – Als gebruikers kiezen om hun e-mailadres te verbergen, krijgen ze een door Apple gegenereerd @privaterelay.appleid.com-adres. Dit kan communicatie en accountbeheer bemoeilijken.

- Meer implementatiewerk dan standaard e-mail-login – Je moet JWT’s verwerken, Apple’s OAuth 2.0 begrijpen en zorgen dat het goed werkt op verschillende platforms.

- Beperkingen in gebruikersgegevens – Apple deelt minder informatie dan Google of Facebook, bijvoorbeeld geen profielafbeeldingen of demografische gegevens.

Wat vind de doelgroep?

ik heb een aantal mensen gevraagd of ze apple sign in gebruiken en of ze het fijn vinden. De meeste antwoorden dat ze het zeker gebruiken omdat het heel makkelijk is en omdat het veilig is met de verificatie. Het overige deel zegt dat ze het niet gebruiken omdat het niet werkt met hun email.


## week 4
Database schema ontwerpen (Christian)
ik heb de database in mongodb ingericht in verschillende gebruikers. zo kunnen we onderscheid maken tussen users er artiesten om dat deze beide verschillende behoeftes hebben op onze app. de users kunnen plaatjes bekijken en in hun collectie stoppen en bij artiesten in hun collectie kijken. artiesten kunnen hun collectie vullen met tattoos die zij kunnen maken om zo in contact te komen met gebruikers die die tattoos willen laten zetten. 
![image](https://github.com/user-attachments/assets/fe4f8a51-a126-4d7e-9425-67c160fa3297)
![image](https://github.com/user-attachments/assets/ec100a58-f7fb-49b4-8815-398c3b43d12d)


## week 5
Database connectie opzetten en werkend maken. ik heb ervoor gezorgd dat de database de data van de form opslaat en dat deze ook weer opgehaald kan worden. 
![image](https://github.com/user-attachments/assets/71bbbb1e-32fc-4094-bbd1-ed1065880fac)
![image](https://github.com/user-attachments/assets/a2434619-c2e8-49c4-b00f-54a2dc4d44c5)


## week 6
Routes aanmaken voor de belangrijkste pagina's (homepage, zoekresultaten, profiel, etc.) Ik heb routes gemaakt voor pagina's die de Front-enders dachten nodig te hebben zodat zij deze alvast kunnen stylen en inrichten. 
![image](https://github.com/user-attachments/assets/a4f69a2a-9157-4024-b9dc-d0c16f57ef62)
![image](https://github.com/user-attachments/assets/937013e9-890a-4e11-950a-0bf5f677ff93)

sessions toevoegen. Ik heb sessions toegevoed om ingelogd te blijven in de website wat belangrijk is voor een aantal functionaliteiten. nu kan ik voor de users en artiesten persoonlijke collecties aanmaken die alleen voor hen zichtbaar zijn. 
![image](https://github.com/user-attachments/assets/0523f64f-bcf2-4655-b4e5-4ead496fbb67)
![image](https://github.com/user-attachments/assets/fd3bc730-2a70-4fd2-bc89-82cd684ca627)



## week 7
collectie bezoekers. users kunnen nu foto's opslaan in hun collectie om ze later terug te zien. de users drukken op de knop en de imageurl wordt opgeslagen in mongodb onder userImages in de user collectie. daarna word op de collectie pagina de array van opgeslagen images van de users getoont.
![image](https://github.com/user-attachments/assets/27be03f5-64c9-475a-9b4a-0f617c82eb97)
![image](https://github.com/user-attachments/assets/5bf4e1a9-2e2d-48e7-bafa-709b80d72795)
![image](https://github.com/user-attachments/assets/6b4776e2-d31a-4a8e-bfba-dbe1519bb08c)

collectie artiest
![image](https://github.com/user-attachments/assets/007240d0-680a-44b1-9ee1-ee4c23452c82)


collectie knop js 
![image](https://github.com/user-attachments/assets/e9c388a4-548e-4248-838a-069e59cda4db)


## week 8
detail id pagina. individuele pagina voor de tattoo foto's. 
![image](https://github.com/user-attachments/assets/9375534c-a527-4c89-ba66-b6828d2d5622)

artist id pagina. op de pagina word de collectie van foto's van de artiest laten zien in een array. 
![image](https://github.com/user-attachments/assets/3153a7e3-da3c-4bbe-8887-68e457d00db8)
![image](https://github.com/user-attachments/assets/acdb8c8f-c760-4476-8c9b-753f5f5d0127)
![image](https://github.com/user-attachments/assets/7437070e-2722-48de-8435-b694508b4f5c)




## week 9
code fixen

eigen posts in jouw collectie. bekijk de posts die jij gemaakt heb in een in je collectie onder de tab "posts".
![image](https://github.com/user-attachments/assets/47f0cb0f-6524-48e1-becc-23b694a27d9b)
![image](https://github.com/user-attachments/assets/4e1ba7fe-e46a-4218-bfe1-42797a9b2cd6)
![image](https://github.com/user-attachments/assets/5ef15109-7256-47f5-982c-7eab26075975)




