wiki Christian

Job stories Christian
1. Wanneer ik een tattoo selecteer wil ik deze kunnen sturen naar anderen, zodat ik het kan delen met vrienden. 
2. Wanneer ik bij mijn profiel kijk wil ik al mijn opgeslagen tattoos zien, zodat ik in 1 oogopslag alles zie wat ik heb geliked. 
3. Wanneer ik een tattoo selecteer wil ik een mapje maken waarin ik soort gelijke tattoos stop, zodat ik mijn verschillende ideeën of smaken kan ordenen. 
4. Wanneer ik een tattoo selecteer met tekst wil ik een optie om dit te vertalen, zodat ik zeker weet wat er staat.  
5. Wanneer ik filter wil ik eenvoudig mijn filters uit kunnen zetten, zodat ik niet hoef te zoeken tussen de filter opties.  

![image](https://github.com/user-attachments/assets/a8a0dac6-5a2e-410d-853f-d2c9024b8c46)




mongodb toegevoegd

- .env file aangemaakt
- mongodb database aangemaakt

![image](https://github.com/user-attachments/assets/957cc2f8-de47-46a8-83ab-ff652c6fa64b)
![image](https://github.com/user-attachments/assets/bdb2fda8-87d5-40e7-b7c9-3e4c95fa707c)



## Feedback moment 2
log in pagina gemaakt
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


