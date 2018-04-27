# Uppgifter
## Minimal insamlings app
### Backend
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