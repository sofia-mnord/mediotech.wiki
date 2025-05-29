## Översikt
Det här projektet är ett webbaserat system för att hantera utlåning och återlämning av medicinteknisk utrustning inom vården. Systemet bygger på webbkomponenter, modulär JavaScript, samt Firebase för autentisering och datalagring.
Applikationen består av separata vyer för:
* Startsida med navigation
* Utlåning (registrera nya lån)
* Återlämning
* Översikt (lista över aktiva lån)

## Huvudkomponenter

### Frontend 
* Byggd med HTML, CSS och JavaScript-moduler
* Använder webbkomponenter för återanvändbara delar:
 - `my-loan-details`: visar detaljer om ett lån
 - `my-overview-table`: visar en tabell över lån
 - `my-loan-form`: formulär för att registrera ett lån
 - `my-return-form`: formulär för återlämning
 - `my-logout-button`: hanterar användarens utloggning

### Backend
* Firebase Hosting
* Firebase Authentication - hanterar inloggning/utloggning
* Firebase Firestore - lagrar data om lån, utrustning, patient, etc.
* Autentisering skyddar alla sidor (auth-guard)
