Het opschonen van de data was een heel proces.
In dit document zal uitleggen hoe ik het opschonen van de enquete heb aangepakt.

## Data
om data te kunnen opschonen heb ik natuurlijk wel data nodig om mee te werken. 
ik heb de enquete bekeken en nagedacht welke column ik wilde opschonen. 
Ik heb ervoor gekozen om iets met coordinate te doen omdat ik daar de meeste uitdaging in dacht te vinden.
Omdat de enquete gevoelige data bevat heb ik een mapje aangemaakt genaamd `input` de inhoud van dit mapje stop ik mijn .gitignore zodat ik niet perongeluk deze informatie kan publiceren. 

In het mapje input heb ik een script staan. deze bevat een variable met de inhoudt van de column uit de enquete. onderin deze script exporteer de variabel zodat ik deze vanuit een andere script kan aanroepen.

## opschonen van de Data
aller eerst import ik de data doormiddel van import. Dit kan ik doen omdat ik in de html in het script tag `type="module"`

om de data op te kunnen schonen heb ik de data in een formaat nodig dat ik er wat mee kan doen. Ik heb een functie geschreven die dat data omzet naar een array. Nu vervolgends heb ik een functie gemaakt die het volgende doet.
1. hij loopt door de array heen.
2. hij kijkt of het item in geen getal is (doormiddel van een functie die checked of het een nummer is)
3. als het geen getal is kijkt hij of er haakjes om het getal staan
4. hij kijkt of het getal een graden teken bevat
5. als het een graden teken bevat dan is de coordinaat in dms formaat doormiddel van een functie zet ik hem om naar decimal formaat.
6. tot slot stopt ie de laatste coordinaten in de array (alles wat wel in het juiste formaat is genoteerd).

Alles werkt naar behoren en ik was al erg tevreden met het resultaat, dacht ik toch dat dit beter kon.
Ik had namelijk alles in for loop geschreven. 

Nu heb ik mijn opschoon functie herschreven met Array.map en dat brengt gelijk een voordeel met zich mee.
1 ik hoef niet meer array op te slaan in een variable.
2 ik hoef de array niet te muteren map maakt er namelijk een copy van.

het probleem wat ik nu had is dat mijn nieuwe array undefined slots bevatte.
dit waren de items die ik niet kon returnen omdat deze gewoon onbreekbaar waren of leeg.
doormiddel van de array.filter functie heb ik dit kunnen oplossen.