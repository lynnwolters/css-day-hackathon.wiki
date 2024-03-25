## Data analyseren + brainstormen en concepten bedenken

We hebben alle vier de minor Information Design succesvol afgerond dus dat is erg mooi meegenomen. We gaan daarom de aanpak van wat we daar hebben geleerd aanhouden. Onze eerste stap was het analyseren van de data en kijken of we daar leuke en interessante vragen uit konden halen. Er kwamen al gelijk wat ideeën bij ons op maar vaak waren ze niet interessant genoeg om daar een visualisatie over te maken, een paar van die ideeën waren:

- Of er een patroon zit in waar de bezoekers vandaan komen elk jaar en waarom
- Een soort 'festival' pagina maken waarbij de sprekers van dit jaar centraal staan
- Of de hoeveelheid views op de video's van de sprekers iets zegt
- Laten zien welke CSS ontwikkelingen doorslaggevend waren

Het laatste idee hebben wij uiteindelijk uitgewerkt. De bedoeling is om een visualisatie te maken van de meest invloedrijke CSS ontwikkelingen die besproken zijn tijdens de CSS Day evenementen. Dit om de life changing ;) functies van CSS te highlighten en bezoekers hierover te informeren. 

## Angle, framing, focus

### Angle: Wat is de boodschap?

Wij willen laten zien wat de meest invloedrijke CSS ontwikkelingen door de jaren heen zijn geweest. Daarnaast gaat CSS Day om het leren van nieuwe technieken en dat willen wij ook toepassen in onze visualisatie / applicatie. We willen de bezoekers op een speelse en unieke manier bekend laten maken met deze belangrijke CSS technieken.

### Framing: Hoe brengen we die boodschap over?

Met een vooral visuele applicatie + tekst en uitleg waarbij je middels een demo gaat leren over de desbetreffende CSS technieken + link naar de bijhorende talks.

### Focus: welke data gebruiken we daarvoor en welke niet? (Variablen)

#### Uit PDF

- Jaar
- Colorscheme
- Link naar CSS Day
- Naam van speaker
- Titel van talk
- Link naar talk
- Invloedrijkste onderwerp per jaar: 

#### Invloedrijkste onderwerp per jaar

- 2013: Media Queries - Daniel Glazman
- 2014: Responsive Design - Ethan Marcotte
- 2015: Flexbox - Zoe Mickley Gillenwater
- 2016: CSS4 Color - Chris Lilley
- 2017: Grid Layout - Rachel Andrew
- 2018: SVG Filters - Sara Soueidan
- 2019: Refactoring (the way we talk about) CSS - Rachel Andrew
- 2022: CSS Variables - Lea Verou
- 2023: Container Queries - Miriam Suzanne
- 2024: Accessibility and CSS - Sara Soueidan

## Mogelijke attributen voor variablen

- Jaar (tekst, positie)
- Colorscheme (kleur)
- Link naar CSS Day (tekst, icoon)
- Naam van speaker (tekst, icoon (foto, illustratie))
- Titel van talk (tekst)
- Link naar talk (tekst, icoon)
- Invloedrijkste onderwerp per jaar: (grootte, positie, kleur)

## Brainstormen design

- Werken met CSS Day kleuren van elk jaar
- Speelse inhoudsopgave om tussen onderwerpen te navigeren
- Klikken op link en naar volgende pagina gaan voor desbetreffende demo
- Einde van demo de bijhorende CSS Day video
- Inhoudsopgave wordt verkleind als je naar demo pagina gaat, schuift naar linksboven op de pagina, demo waar je in zit wordt gehighlight en de andere demo's opacity .2, als je eroverheen hovert krijgt die de kleur die bij dat jaar hoort en kan je er naar toe door erop te klikken

## Schetsen

We willen de sprekers een eigen illustratie geven en die krijgen waarschijnlijk de kleur van dat CSS Day jaar.

![IMG_2232](https://github.com/lynnwolters/css-day-hackathon/assets/47858242/f070601a-5280-4fc7-b159-cfc67c1bd3c0)

## Prototypen

### Eerste prototype

<img width="650" alt="Scherm­afbeelding 2024-03-25 om 14 44 43" src="https://github.com/lynnwolters/css-day-hackathon/assets/47858242/64cf8ed7-5d29-4fb0-91fd-cc2dd183ace4">

## Feedback concept en ontwerp

### Krein

Leuk idee maar na 2022 kan je eigenlijk niet één onderwerp kiezen omdat heel veel onderwerpen belangrijk zijn. Wij hadden als 'oplossing' bedacht om dan meerdere poppetjes in één poppetje te stoppen maar kwamen er al snel achter dat dat erg moeilijk coderen is. Daarnaast zou dit problemen opleveren met het navigeren op de demo pagina. Nu hebben we bedacht dat als een jaar meerdere onmisbare talks heeft dat we die op dezelfde demo pagina zetten en dat een demo pagina dus eigenlijk voor een jaar staat in plaats van voor één spreker.