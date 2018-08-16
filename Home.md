# Feature requests
* Möjligheten att lägga in information om respektive person i from av text, bilder, lenkar, facebookid, ...
* Jag vet någon kanske var det du Håkan som gick omkring med släktträdet i Västerås och bockade av alla den pratat med. Vore kul om det fanns en sådan funktion i appen

# Fokusförslag
## Minimal insamlings app
* Navigera släktträdet trädet
* Ladda upp nya bilder (croppa, detektera ansikten, välja detektion)
* Editera släktträdet
* Bjuda in nya användare från släkten
* Inloggning/Resetta lösenord

## Mer fancy insamlings app
* Authentiseringen i swagger ui:t
* Övergirpande designen
* Funktionaliteten
* Phonegap/Cordova variant med bättre integration av mobil kameran
* Native android app
* Nativ ios app
* Logga in mha google/facebook/... konto
* Rita ut var alla bor på en karta och animera den över tiden

## Backend
* Användardatabas och inlogning
* Databas för att spara Individual och Family entries
* Ström av updateringar från entries databasen
* Storage lösning för bilderna
* Email invites, be om nytt lösen per email
* Hantera multiple träd från en och samma backend
* AWS/firebase/... backend

## Övrigt
* Google efter färdiga lösningar som vi kan använda istället
* Kolla upp de legala aspekterna och sätt ihop ett klick avtal om det behövs. Utred om vi kan hosta det hela på tex aws eller om vi behöver egna servrar.
* Börja samla in bilder

# Frontenddesignförslag
* LoginView - Låter dig mata in email och lösenord för inloggning samt be om nytt lösenord om du glömt det.
* TreeView - En vy där man kan navigera släktträdet som visar en ättling (bild och namn) tillsammans med sin(a) ingifta och deras barn och barnens ingifta och pilar för att navigera uppåt/neråt i trädet.
* IndividualView - Genom att klicka på en person i TreeView visas den personen bild i fullskärm tillsmans med namn och övrig info.
* EditIndividual - Edit knapp i IndividualView gör vyn editerbar så man kan ändra info samt läga till och ta bort respektive, barn och bilder.
* InviteIndividual En knapp i IndividualView låter dig bjuda in individen till systemt efter att ha frågat om email och satt ett slumpmässigt lösenord som skickas i en email inbjudan.

