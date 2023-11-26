# Development - Part 2 : Tech stacks

## CodeQuest Kortrijk: De Programmerende Avonturier

### Programmeertalen:

**Server-side (Backend):**<br>
_Programmeertaal:_ C#
_Database:_ MongoDB

**Client-side (Frontend):**<br>
_Programmeertalen:_ JavaScript (met behulp van bibliotheken zoals jQuery)
_Game Engine:_ Unity is een sterke keuze voor het ontwikkelen van interactieve 3D-omgevingen.

**Communicatie tussen Frontend en Backend:**<br>
_WebSockets:_ Gebruikt voor real-time communicatie tussen client en server, wat belangrijk is voor een interactief spel.

**Sound/Light Effects:**
- Web audio API: geschikt voor het afspelen van geluidseffecten in de frontend

**Projectie:**
- Een normale projector voor het projecteren van de game op een bepaald opervlak. 
- Hierbij Kunnen matte/andere oppervlakken gebruikt worden voor het beter projecteren en de zichtbaarheid.

**Ontwikkelingstools en Opslag:**
- _Git:_ Voor versiebeheer.
- _GitHub:_ Voor hosting van de codebase en samenwerking met klant.

**Informatiebord en Moeilijkheidsniveaus:**
- _Unity UI:_ voor het tonen van extra informatie of achterhalen van fouten in de code bv een hoofdletter die niet gebruikt is en wel verwacht werd...

**Optionele elementen:**
- Voor optionele elementen zoals geluidseffecten of lichtsignalen, zou je bibliotheken kunnen gebruiken die geschikt zijn voor de programmeertaal die je hebt gekozen.

**Hosting:**
- Heroku omdat dit gebruiksvriendelijk is en zo makkelijk opzetbaar voor kleinschalige projecten. 
- Als ze het later willen schalen of vergroten kunnen ze overschakelen naar Google Cloud Platform.
- Computer,Toetsenbord, scherm
- Er moet een scherm zijn om de UI op weer te geven zodat de gebruiker zijn inputs kan typen en zien. 
- Er moet feedback op de code kunnen gegeven worden.  
- Normale bewegingen kunnen miss aan de hand van een joystick maar dit kan ook met code input. Er is dus ook een toetsenbord nodig.

## Progressive Web Application: 

### Frontend:

**React:**
- React is een populaire JavaScript-bibliotheek voor het bouwen van gebruikersinterfaces. Het is zeer geschikt voor het ontwikkelen van progressieve web-apps.
- React is een javascript bibliotheek die goed kan gebruikt worden voor deze PWA, het is gebruiksvriendelijk en het is zeer geschikt voor ontwikkelen van PWA's

**React Router:**
- Voor het beheren van de navigatie/route binnen de PWA.

**Mapbox of Google Maps API:**
- Voor het weergeven van kaarten en het plannen van routes op basis van de AI-gegenereerde gegevens.
- QR Code Scanner Library (bijv. react-qr-reader):
- Voor het scannen van QR-codes.

**IndexedDB of Local Storage:**
- Om de voorkeuren van de gebruiker lokaal op te slaan. Of om mogelijke code op te slaan die de volgende gebruiker achteraf ook kan gebruiken.

### Backend:

**Node.js:**
- Een JavaScript-runtime die wordt gebruikt voor het uitvoeren van de serverzijde van de PWA.

**Express.js:**
- Een webframework voor Node.js, dat helpt bij het opzetten van de server en het definiëren van API-routes.

**MongoDB:**
- Voor het opslaan van gebruikersvoorkeuren en locatiegegevens.
- Machine Learning Service (bijv. TensorFlow.js):
- Voor het gebruiken van de AI-algoritmen die de routes genereren op basis van de gebruikersvoorkeuren.

### Progressive Web App (PWA) Functionaliteiten:
**Service Worker:**
- Voor het mogelijk maken van offline functionaliteit en caching van statische bronnen.

**Web App Manifest:**
- Voor het definiëren van metadata van de app, zoals pictogrammen en kleuren, om de PWA een app-achtige uitstraling te geven.

**Push-notificaties (optioneel):**
- Als je pushmeldingen wilt implementeren.

### Hosting:

**Netlify, Vercel:**
- Deze platforms bieden eenvoudige hostingoplossingen voor statische bestanden en kunnen goed werken voor een PWA.



