# Intro
Op deze wiki omschrijf ik mijn ontwikkeling en proces bij Project Tech. Dit laat ik zien door middel van de CMD-Competenties.

Voor dit project hebben wij een webpagina gemaakt waarop je samen met andere concertliefhebbers naar een evenement kan rijden (carpoolen). In het groepje was ik niet per se een leider, maar kwam ik vaak wel met het initiatief om wat toe te voegen of aan te passen, of om ergens mee te helpen waar dat nodig was. Mijn taken waren voornamelijk de:
* Login & registratie pagina.
* User pagina.
* Review's laten zien & aanmaken
* Listings maken & joinen.
* CSS voor index, gekozen-concert & listings.

## 1. Oriënteren en begrijpen

Op het begin van ons proces moesten wij een idee bedenken waarop we onze website gingen baseren. Hier kwamen de 3 volgende ideeën uit:
1. Een carpool app voor concerten
2. Een stedentrip app, waar je een route uitgestippeld krijgt op basis van de aangegeven eisen. (musea, concerten etc)
3. 
Uiteindelijk hebben we voor het eerste idee gekozen. Deze sprak ons het meeste aan en hadden we al een goed idee wat voor API we ervoor konden gebruiken.

Vervolgens hebben we gekeken naar gebruikersbelangen. Hierbij hebben we 2 persona's gemaakt: de bestuurder & de passagiers. Hier kwam voornamelijk uit dat de passagiers zo makkelijk mogelijk hun concert & een auto willen vinden om mee te gaan. Dit kan bijvoorbeeld door middel van logische filters & een duidelijke & intuïtieve UI. Ook moeten ze alle listings goed kunnen vergelijken zodat ze de meest voordelige kunnen kiezen. De bestuurders willen zo makkelijk mogelijk hun listing toevoegen aan de app, en duidelijk zien wie meegaat, en waar ze dan heen moeten om hun op te halen. We hebben ook nog Job Stories gemaakt, deze staan in de algemene wiki.

## 2. Conceptualiseren & verbeelden

Op basis van de gebruikerseisen & Job Stories, zijn we bezig gegaan met een Lo-fi schets van onze web app. Hier waren we echt alleen bezig met de indeling & werking van de app. We waren hier aan het bedenken hoe de bestuurders hun auto zo makkelijk mogelijk hun auto kunnen toevoegen, en hoe de passagiers zich vervolgens makkelijk aan deze listing kunnen toevoegen, hier was ik best actief mee bezig. Uiteindelijk hebben we ervoor gekozen om de gebruiker een optie te geven als ze een concert hebben geselecteerd om hun auto aan te bieden, of juist een auto te zoeken.
[[https://github.com/Freddy-W/tech-matching/blob/main/static/images/app-1.png|alt=app design 1]]
[[https://github.com/Freddy-W/tech-matching/blob/main/static/images/app-2.png|alt=app design 2]]

## 3. Prototypen & uitwerken
Na het afronden van het concept & het design ben ik begonnen aan de log in & registratie pagina. Hiervoor moest ik data sturen van en naar de database; op het begin was dit best wel lastig om onder de knie te krijgen, maar na wat YouTube video's kijken, websites zoals stack overflow & de wiki van MongoDB bekijken, heb ik gekozen om **Mongoose ** te gebruiken. Ook heb ik er natuurlijk voor gezorgd dat de wachtwoorden op een veilige manier bewaard worden door middel van **bcryptjs**. Deze encrypt de wachtwoorden en slaat deze op in de database. 
We hebben met het groepje afgesproken dat we beginnen met puur en alleen functionaliteit van de pagina. De CSS komt pas als laatste aan kaart, zodat eerst alles goed werkt voordat we het er goed uit laten zien. 
Een van de grootste dingen waar ik tijdens het coderen tegen aanliep was de juiste info meegeven naar de volgende pagina (listing id, event id, user id vooral). Hierdoor was het veel worstelen met variabelen doorgeven aan de volgende pagina & deze op de juiste manier laten zien.
Mijn favoriete pagina om te maken was de individuele listings pagina, hier kwam toch alles samen waar ik aan had gewerkt, en dat maakte het heel fijn om aan te werken

### Log-in pagina
Voor de log in & registratie pagina was het mijn eerste keer dat ik met MongoDB werkte, hierdoor was het veel dingen proberen en uitvogelen hoe het werkte. Nadat ik de informatie had gepost op de database, en deze ook weer terug kon halen om te checken of een user wel echt bestond, moest ik ook opslaan dat ze ingelogd waren om pagina's zoals de listing aanmaken & joinen werkend te maken. Hiervoor had ik sessions gebruikt. Sessions slaan de informatie van de user 1 dag in de cookies op, zodat ze ingelogd blijven.

### Listings pagina

### User pagina

### Reviews pagina

## 4. Evalueren

Beroepstaken en -activiteiten
Organiseert gestructureerde gebruikerstests en evaluaties met belanghebbenden, verzamelt waardevolle feedback op het product en verwerkt deze op een effectieve manier in het ontwerpproces. Reflecteert kritisch op eigen ontwerpkeuzes.

Bewijslast

    Verslag van gestructureerde evaluatiemethode

5. Samen ontwerpen

Beroepstaken en -activiteiten
Reflecteert kritisch op eigen rol en handelen binnen het team, vraagt hier regelmatig feedback op en verwerkt deze teneinde het teamproces te verbeteren en de persoonlijke ontwikkeling te sturen. 
Presenteert het ontwerpproces gestructureerd en overtuigend aan teamleden en andere belanghebbenden, met duidelijke argumentatie en visuele ondersteuning.

Bewijslast

    Zelfreflectie in wiki
    Quotes/verslag van
    feedbacksessies
    Hulp vragen aan teamleden
    Presentatie feedbacksessies en eindpresentatie

6. Professioneel en georganiseerd ontwerpen

Beroepstaken en -activiteiten
Ontwikkelt een gedetailleerd projectplan met taken en verantwoordelijkheden, en houdt nauwkeurige documentatie bij van alle fasen van het ontwerpproces, inclusief notulen, beslissingen en feedback van belanghebbenden.

Bewijslast

    Projectplanning in GitHub (kanban)
    Verslaglegging in GitHub (wiki)

7. Vakkundig en onderzoekend ontwerpen

Beroepstaken en -activiteiten
Ontwerpt volgens professionele standaarden zoals WCAG-richtlijnen, technische specificaties en visuele hiërarchie en consistentie, en integreert deze correct in het eindproduct.

Bewijslast

    standaarden
    performance
    security
    toegankelijkheid
    coding standards, linters, 
    visuele hiërarchie en consistentie,
    user interface principes
