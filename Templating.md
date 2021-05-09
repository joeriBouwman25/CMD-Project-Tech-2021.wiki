# Templating

Voor mijn applicatie ga ik een templating engine gebruiken, maar wat is een templating engine eigenlijk?

## Wat is een Template Engine?

Een template engine gebruik je om statische HTML bestanden met dynamische waardes te kunnen renderen in de browser. Waar je bij Vanilla HTML beperkt bent in het aantal waardes dat je een element kan geven en deze niet realtime kunt laten aanpassen is dit met een template engine wel mogelijk. Een template engine helpt je ook tijd besparen, omdat je in een document dezelfde stukken kunt inladen scheelt dit HTML typen.

Je kan dus zeggen dat een template engine een een engine is die bestanden met data combineert en aanpast en dit aan de gebruiker in de browser serveert.

## Welke template engines zijn er?

Ik heb een aantal template engines onderzocht om te kunnen bepalen welke engine ik voor mijn project wil gaan gebruiken.
De volgende engines heb ik onderzocht:

* EJS
* Handlebars
* pug

Ik zal voor elke engine mijn bevinden uitleggen en hier uit een keuze maken.

### EJS

Allereerst heb ik gekeken naar EJS, tijdens de les werd deze engine al benoemd en daarom ben ik deze als eerst gaan onderzoeken.
EJS Staat voor Embedded Javascript Templates. EJS focused zich zoals de naam al zegt puur op javascript. Door middel van gemakkelijke javascript code kunnen de HTML pagina's gerenderd worden. Hierbij is het ook mogelijk om gemakkelijk dynamische data in de statische html toe te voegen. De manier waarop zie je in de volgende code.

```
let ejs = require('ejs');
let voorbeeld = ['ejs', 'template', 'engine'];
let html = ejs.render('<%= voorbeeld.join(", "); %>', {voorbeeld: voorbeeld});
```

Door middel van javascript is het mogelijk om _let voorbeeld _ aan te passen en te updaten waardoor de uitkomst in de HTML file steeds anders kan zijn, dit is handig wanneer je een HTML pagina hebt waarin verschillende dingen gerenderd moeten worden zonder steeds een nieuwe pagina te hoeven schrijven.

### Handlebars

Als volgt heb ik gekeken naar Handlebars, een templating engine die ik eerder ben tegen gekomen in projecten maar nooit volledig ingedoken ben. Handlebars focused zich op semantische templates en werkt goed samen met node.js, chrome, firefox en safari. Je kunt javascript gebruiken om je template in te laden en in de handlebars file zelf de bekende HTML tags blijven gebruiken. Ook met handlebars kun je dynamische data inladen, deze data worden tussen dubbele curly brackets geplaatst zo dus: 
```
<p>{{data}}</p>
```
 De templates worden in een main handelaars bestand in geladen waarin je zelf dingen aan kan toevoegen, stel je hebt een header of footer die overal hetzelfde is kun je deze overal terug laten komen en maar een keer te schrijven.

### Pug

Ook pug is een template engine die gebruik maakt van javascript en node.js, en is redelijk hetzelfde als EJS ook hier heb je HTML paginas waar je delen pug in rendert en de mogelijkheid hebt om dynamische data te genereren. Met pug werk je in een index.pug file waarin je je template opbouwt, deze kan er als volgt uit zien:
```
doctype html
html(lang='en')
 head
   title Hello, World!
 body
   h1 Hello, World!
   div.pug
     p Voorbeeld
```

de uitkomst hier van zal er in HTML zo uitzien:

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Hello, World!</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
    <div class="pug">
      <p>Voorbeeld</p>
    </div>
  </body>
</html>
```

## Conclusie

ik heb gekeken naar de drie template engines, twee die vanuit school werden aangeraden en één die ik al eerder ben tegengekomen. 
alle drie de engines lijken me goed te werken met praktische oplossingen. Uiteindelijk heb ik gekozen voor handlebars, hoewel ik weet dat hier soms wat haken en ogen aan kunnen zitten wil ik toch graag met deze engine werken. Het format dat je een main.hbs pagina hebt waar je templates inlaadt lijkt mij prettig werken en wil dan ook meer te weten komen over het gebruik van handlebars.
vandaar dat mijn keuze voor template engine handlebars is geworden.
