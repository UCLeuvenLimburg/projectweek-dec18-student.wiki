# Voor de mensen met GitHub-problemen

Deze instructies zijn bedoeld voor de volgende studenten:

* Zij die geen team hebben kunnen opstellen
* Zij die wel een team hebben kunnen opstellen maar niet alle leden hebben kunnen joinen

Eén teamlid moet de volgende stappen uitvoeren (haal er idealiter een coach bij voor de zekerheid):

* Ga naar [deze pagina](https://github.com/UCLeuvenLimburg/projectweek-dec18-student)
* Klik rechtsboven op de fork knop. Hierbij maak je je eigen kopie van de repo en bij jij de owner.
* Eénmaal de repo klaar is, ga naar settings
* Ga naar Collaborators & teams (links)
* Invite je andere teamleden.


Hierna moeten alle teamleden de volgende instructies uitvoeren:

* Op de hoofdpagina van de repo, klik op "Clone or download" (groene knop rechts)
* Kopieer de URL
* Open Git Bash
* Voer in: `git clone URL`. Dit downloadt alle bestanden (mvc en bejeweled oefeningen). Op zich zijn deze niet nuttig en je kan deze negeren. Het belangrijkste is dat je nu een repo hebt waar je je bestanden met elkaar kunt delen. Het eenvoudigste is om een nieuwe directory aan te maken en daarin je Bejeweled-kloon te plaatsen.

De mvc/bejeweled oefeningen hoef je niet te uploaden. Deze dienen louter als first steps.


# Doelstellingen

In vakken zoals Algoritmisch Denken en BOP is het de bedoeling dat je bepaalde competenties verwerft,
zoals het leren schrijven van algoritmes met de `if`, `while`, `for`, ... of het opbouwen van klassen. Dit wordt doorgaans bewerkstelligt door een (lange) reeks oefeningen aan te bieden die een duidelijk pad vormen naar het einddoel.

Algoritmisch Denken biedt bijvoorbeeld een hoofdstuk "Tetris" aan waar je stapsgewijs Tetris opbouwt.
Je krijgt de opdracht specifieke functies te schrijven. Welke functies dat zijn en wat ze exact moeten berekenen werd volledig door de opsteller van het hoofdstuk bepaald. Als je de instructies volgt, kom je zonder omwegen
uit op een werkende Tetris. In zekere zin speel je de rol van de bouwvakker die het plan van de architect volgt.
Door ons binnen het vak Algoritmisch Denken te focussen op één facet van software-ontwikkeling, verloopt
het leerproces efficiënter.

Nu is echter het moment aangebroken om geconfronteerd te worden met het architectuuraspect:
we willen je zelf laten ontdekken hoe je stapsgewijs een programma opbouwt, welke functies
je moet definiëren, je zelf je code laten testen. We willen je laten ervaren
hoe je kleine stappen moet nemen, hoe je je code zal moeten herschrijven of zelfs weggooien,
je informatie laten opzoeken en om hulp ~~smeken~~ vragen aan meer ervaren medestudenten.

Kortom, we willen je laten knoeien, je laten vallen en opstaan, je tegen de spreekwoordelijke lamp laten lopen, en je laten nadenken hoe je dit had kunnen voorkomen. De projectweek is het omgekeerde van een vak: er is geen duidelijk afgelijnd doel en dus ook geen mooi verlicht pad, enkel de ontdekkingsreis.

Welkom in de wondere wereld van software engineering!



# Project

De opdracht is vaag maar eenvoudig: maak je eigen Bejeweled-kloon. Je bent vrij je eigen spelregels en uitbreidingen te implementeren. Als je wil, kan je hier meteen aan beginnen.

We bieden je echter toch een beetje hulp aan.

## MVC

In de repository staan twee Algoritmisch Denken-achtige reeksen oefeningen.
De eerste heet MVC en legt je uit hoe je een interactief programma kan schrijven.
We raden je aan hiermee te beginnen.


## Bejeweled

Hierna kan je beginnen aan de Bejeweled reeks. Dit is bedoeld als "bekend voorkomende oefeningen", een kick-start om je begonnen te krijgen.

Deze oefeningen zijn absoluut niet heilig: je kan gerust andere regels implementeren. Het enige gevolg
is dat de tests niet zullen werken, maar dit is van geen belang.

# p5.js

Hier ligt de echte uitdaging, hier worden de training wheels achterwege gelaten.

Bij het schrijven van software, bv. spellen, zal men altijd steunen op een library:
een reeks functies/klassen die bepaalde functionaliteit aanbieden. Wil je een spel schrijven,
kan je voor de graphics gebruik maken van [DirectX](https://en.wikipedia.org/wiki/DirectX),
[Vulkan](https://en.wikipedia.org/wiki/Vulkan_(API)), ... Deze libraries geven je toegang tot je 3D kaart.

Hierbovenop gebouwd zijn er game engines zoals [Unity](https://en.wikipedia.org/wiki/Unity_(game_engine)) of
de [Unreal Engine](https://www.unrealengine.com/en-US/what-is-unreal-engine-4). Deze laatste wordt bijvoorbeeld
[o.a. gebruikt](https://en.wikipedia.org/wiki/List_of_Unreal_Engine_games#Unreal_Engine_4) door Fortnight, PUBG en de Borderlands spellen. Om deze engines te gebruiken moeten we echter C++ of C# gebruiken. Dat is pas voor volgend jaar.

Binnen deze projectweek maken we gebruik van [p5.js](https://p5js.org/). Dit is
een gratis JavaScript library waarmee je in de browser interactieve audiovisuele programma's kunt schrijven.
Bij het leren werken met een nieuwe library is het belangrijk dat je je eenvoudige doelen oplegt
en deze probeert te verwezenlijken. Baby steps!


# Werkwijze

Jullie werken in teams en worden geholpen door coaches (derdejaars studenten).
Wanneer jullie hen om hulp vragen, laat ze niet zomaar het probleem oplossen,
maar laat hen uitleggen hoe de oplossing in elkaar steekt.

## Git

Hieronder vind je enkele nuttige Git-commando's.
In het begin zal je vermoedelijk heel wat steunen op de hulp van coaches.

### Afhalen van de repository

Het downloaden van de reposistory moet eenmalig gebeuren.
Dit gebeurt in de shell met

```
# Dit is commentaar
# Typ onderstaande regel over, maar laat de $ achterwege

$ git clone URL

# De conventie is dat $ aangeeft welke regel je moet intypen.
# Regels zonder $ zijn output die je krijgt.
```

waarbij de URL afkomstig is van GitHub Classroom.


### Uploaden van je wijzigingen

```
# Voor elk bestand dat geupload moet worden
$ git add FILENAME

# MSG is een korte boodschap. Vergeet de " " er niet rond
$ git commit -m "MSG"

# Uploaden
$ git push
```

### Afhalen van andermans wijzigingen

```
# Eerst eigen bestanden bewaren
$ git add FILENAME
$ git commit -m "MSG"

# Binnenhalen
$ git pull
```

Kijk goed naar de output! Als er merge conflicts zijn, vraag om hulp.

# Ideeën voor uitbreidingen

* Naast gewone "jewels" ook jokers invoeren die kunnen instaan voor elke kleur.
* Bonusjewels die voor meer meetellen.
* Twee spelers waarbij bepaalde kleuren (bv. rood) health afpakken van de andere speler.
* Elke kleur laten overeenkomen met een resource, bv. mana. Een rode ketting maken levert rode mana op. Met voldoende mana kan men spreuken toepassen die het speelbord beïnvloeden (bv. alle rode jewels weg, een volledige rij weg, etc.)
* Een simpele AI implementeren:
  * Simpele AI: zoekt naar geldige move
  * Betere AI: verkiest interessante kettingen (hangt af van exacte spelregels)
* Animaties invoeren
* Geluid afspelen
* High scores
* Tijdslimiet
