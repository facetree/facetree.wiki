# Uppgifter
## Minimal insamlings app
### Backend
* Användardatabas och inlogning, email invites, be om nytt lösen per email
* Databas för att spara Individual och Family entries
* Ström av updateringar från entries databasen
* Storage lösning för bilderna
### Frontend
* LoginView - Låter dig mata in email och lösenord för inloggning samt be om nytt lösenord om du glömt det.
* TreeView - En vy där man kan navigera släktträdet som visar en ättling (bild och namn) tillsammans med sin(a) ingifta och deras barn och barnens ingifta och pilar för att navigera uppåt/neråt i trädet.
* IndividualView - Genom att klicka på en person i TreeView visas den personen bild i fullskärm tillsmans med namn och övrig info.
* EditIndividual - Edit knapp i IndividualView gör vyn editerbar så man kan ändra info samt läga till och ta bort respektive, barn och bilder.
* InviteIndividual Edit knapp i IndividualView låter dig bjuda in individen till systemt efter att ha frågat om email och satt ett slumpmässigt lösenord som skickas i en email inbjudan.
### Övrigt
* QA testare som plockar ändrignar utvecklarna checkar in på master branchen, testar av dem och updaterar produktions varianten på prod branchen.
## Förbättringsideer
### Backend
* AWS/firebase/... backend
* Hantera multiple träd från en och samma backend
### Frontend
* Phonegap/Cordova variant med bättre integration av mobil kameran
* Native android app
* Nativ ios app
### Övrigt
* Logga in mha google/facebook/... konto
* Rita ut var alla bor på en karta och animera den över tiden
## Andra uppgifter
* Gör en mer ordentlig design av ett frontend
* Skriv en alternativ fronten i ditt favoritframework
* Skriv en alternativ backen i ditt favoritspråk
* Google efter färdiga lösningar som vi kan använda istället
* Kolla upp de legala aspekterna och sätt ihop ett klick avtal om det behövs
