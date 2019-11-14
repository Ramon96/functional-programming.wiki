## De introductie
Maandag 11 November hebben we onze les eerste les van D3 gehad. Laurens gaf een les van de basis dingen die handig zijn om te snappen van D3. Hij gaf een paar handige tips en tricks mee en liet een paar voorbeelden zien die hij met D3 had gemaakt. Omdat D3 veel gebruik maakt van SVG's was het aan ons om zelf een SVG te maken. 

[Dit is hoe ik het heb geschreven](https://github.com/Ramon96/functional-programming/blob/master/eigensvg/index.html)
En dat ziet er dan zo uit 
![Een kat](https://github.com/Ramon96/functional-programming/blob/master/documentation/ced0daf95a63fa63f46a494a2a56f1e5.png)
Ik heb een katje gemaakt. Doormiddel van CSS animations zorg ik ervoor dat de vacht van kleur veranderd.

## Learning the ropes
D3 is als beginner best lastig om zomaar in te springen. Daarom heb ik wat tutorials gekeken en meegedaan.
Ik begonnen met een tutorial die je leert hoe je een smiley maakt met de hulp van D3
[Daar heb ik deze video voor gebruikt](https://www.youtube.com/watch?v=-RQWC4I2I1s&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=4)

[Dit is er dan uitgekomen](https://vizhub.com/Ramon96/6704148baa5e484b9977e4def88bf8c7)
### Wat heb ik geleerd tijdens deze les
* Ik heb geleerd hoe je met Vizhub moet werken. Het fijne van vizhub is dat ik op elke computer verder kan werken, en dat er een bundeler in zit waardoor ik fijn weg in Es6 kan schrijven. 
* Ik heb geleerd hoe je de modules van d3 moet inladen, en hoe je kan opzoeken welke modules je nodig hebt. 
* Ik heb geleerd hoe je svg elementen maakt met D3 en hoe je deze kan stylen
* Ik heb geleerd hoe je met d3 animatie's kan maken
* Ik heb geleerd dat je de d3 functie's kan chainen.

Ik zag in de playlist al snel een uitleg van een kaart staan
dus ik heb meteen [deze video](https://www.youtube.com/watch?v=Qw6uAg3EO64&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=15) bekeken. 

[Dat is dan zo geworden ](https://vizhub.com/Ramon96/49ef3212c0d9487091e48686235bdc3d)
Hier hoe je een kaart maakt in D3 en hoe je deze ook meteen kan stylen. 

Ik ben daarna door gegaan naar [deze video](https://www.youtube.com/watch?v=9ZB1EgaJnBU&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=16) waar Curran uitlegt hoe je met hele simpele truckjes leuke interactie kan toevoegen.
Ik heb hier geleerd hoe je met de kleinste moeite interactie kan toevoegen wat grote impact kan hebben. 

Op dit punt begon ik wel het idee te krijgen dat ik D3 een beetje begon te snappen. 

## Iterreren tot het einde
Je kan in vizhub heel mooi je projecten **Forken** Dit vond ik fantastisch, als ik dan even snel iets wilde uitproberen maakte ik gewoon een fork en dat wist ik dat ik gerust een versie terug kan gaan.

Ik zat ontzettend in de knoei toen ik hard coded data op een kaart probeerde te plotten. Dan was de return value niet goed, dan kreeg ik in de console te horen dat ik een NaN (not a number) meegeef. Ik kon mijn haren wel uit mijn kop trekken. Toen kwam ik uiteindelijk op [dit voorbeeldje](http://bl.ocks.org/lokesh005/7640d9b562bf59b561d6) terecht.

Ik probeer het uit, en wat? **het werkt!** (Een dag voor de oplevering kwam ik erachter dat mijn docent Laurens een heel mooi voorbeeldje had geschreven wat een hele hoop hoofdpijn had kunnen besparen)
[Dit is de uitkomst hiervan](https://vizhub.com/Ramon96/60ad57fdbc6349e69b5ad05f3461127b)

Nu was ik eigenlijk niet ver meer van huis. 
Mijn missie's waren nu als volgt
* haal de gewenste data op uit Sparql
* tover deze data op in een form dat ik deze kan plotten op de kaart
* haal de categorien op

En uiteindelijk is dit mijn eindresultaat


### Klein probleempje
Er zijn 2 problemen waar ik nog niet helemaal over uit ben maar wel over na heb gedacht.
**Probleem 1**
de eerste category haalt 10.000 maskers op en dit het limit van mijn endpoint. 
Ik heb besloten om mij niet teveel bezig te houden met dit obstakel. Ik word er uiteindelijk niet op beoordeeld wat ik allemaal met sparql kan en D3 is met de tijd die ik heb al een groot genoegen uitdaging voor mij.


**Probleem 2**
Er zijn mogelijk punten op de kaart die precies dezelfde lat en long waardes hebben als andere maskers. 
Ik zou dit misschien kunnen oplossen doormiddel van een heatmap, alleen dan wordt het moeilijk om mogelijk onderscheid te maken tussen de categorien, dat is de rede dat ik niet voor deze oplossing heb gekozen. 
Ook zou ik het bolletje groter kunnen maken, maar dan lijkt het net alsof er heel veel van dezelfde masker op die locatie zit dus dat zou de vekeerde indruk overbrengen. Daarom heb ik ervoor gekozen om dit niet te bestrijden.