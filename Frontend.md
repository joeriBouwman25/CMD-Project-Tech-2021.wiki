## Inhoudsopgave
  1. [Week 1: Bevindingen over Progressive Enhancement](#-Week-1:-Bevindingen-over-Progressive-Enhancement)
  2. [Week 2: Codeplan](#-Week-2:-Codeplan)
  3. [Week 3: Scope & Context](#-Week-3:-Scope-&-Context)
      - [Scope](##-Scope)
      - [Context](##-Context)
  4. [Week 4: Hoisting & Closure](#Week-4:-Hoisting-&-Closure)
      - [Hoisting](##-Hoisting)
      - [Closure](##-Closure)
 
# Week 1: Bevindingen over Progressive Enhancement

Het web is ontworpen om zo toegankelijk mogelijk te zijn ongeacht wie of waar je bent en ongeacht het apparaat dat je gebruikt om het web te bezoeken. Progressive enhancement speelt hier een belangrijke rol in.

Progressive enhancement zorgt namelijk dat, ongeacht welk apparaat je gebruikt, je altijd de gewenste waardes terugkrijgt bij het browsen op een website. Conceptueel gezien is Progressive enhancement een basis voor een user experience. Wanneer de browser het ondersteund wordt er aan deze basis steeds meer verbeteringen toegevoegd zodat je zowel op je telefoon als op je laptop als op je tablet of welk apparaat dan ook een unieke gebruikers ervaring beleefd.

Belangrijk bij progressive enhancement is dat er op de eerste plaats wordt gekeken naar de content. De content moet duidelijk en goed werken in elke browser. Dit verkrijg je door schone en semantisch correcte HTML te schrijven. Wanneer je deze op zichzelf staande HTML weergeeft in je browser kan de content nog steeds nuttig zijn voor de gebruiker.

Nu je de HTML schoon en kloppend hebt neergezet ga je op de tweede plaats kijken naar CSS. CSS gebruik je om je content zo vorm te geven dat deze prettig is voor je gebruiker. Enhancement wordt automatisch toegepast in CSS, als een browser niet ondersteunend is wordt dat deel van de CSS genegeerd. Zo kun je enhancement verder uitbreiden door de gebruikservaring in CSS ondersteunende browsers nog beter te maken met CSS en browsers die het niet ondersteunen hiermee niet te slopen.

Ten derde en als laatste kan je voeg je Javascript toe aan je website. Met Javascript voeg je actie toe aan je gemaakte enhancement &quot;lagen&quot;. Veel mensen die net beginnen op het internet zetten om veiligheidsredenen javascript uit ook ondersteund niet elke browser dezelfde javascript functie. Wanneer je HTML en CSS volgens het progressive enhancement principe is opgebouwd zal dit geen problemen geven omdat de website ook in staat is om zonder Javascript te draaien. Voor de mensen die javascript wel gebruiken of een moderne browser gebruiken zal de website optimaal werken maar zonder functioneert deze ook nog.

De drie stappen die ik hierboven uitleg zou je kunnen vergelijken met een pinda M&amp;M.

De eerste stap (of laag) is HTML, stel jezelf dit voor als de Pinda in het midden van de M&amp;M.

Om de pinda heen ga je de tweede stap of laag toevoegen, namelijk CSS. CSS is de chocola om de pinda heen. De opmaak om de basis.

Als laatste voeg je de harde glazuurlaag om de chocola en de pinda heen toe. De glazuur laag wordt vertegenwoordigd door Javascript die je als laatste aan je HTML en CSS toevoegt.

![PE Pinda](https://alistapart.com/wp-content/uploads/2012/07/m-m.jpg?w=960)

Zonder de glazuur laag is de chocola met pinda nog steeds lekker. Als je de chocola weghaalt is deze misschien wel minder lekker maar de pinda kan je nog steeds eten. Zo werkt dit ook in browsers maar dan niet met eten maar in het gebruik van de website.

Hoe pas je Progressive Enhancement nou toe in je eigen website? Je kan progressive enhancement in je eigen website toepassen met een aantal technieken. Een hiervan is de zogenoemde &quot;_cutting the mustard&quot;_ techniek waarbij je eerst een basis maakt van HTML en minimale CSS. Vervolgens ga je kijken of er een verouderde of moderne browser wordt gebruikt door de gebruiker. Dit doen we met feature detect zoals opgeschreven in de volgende code:
```
if (&#39;querySelector&#39; in document) {
 // enhance the application
}
```
De code checkt of je op een verouderde of moderne browser werkt, wanneer je browser verouderd is zal alleen de HTML en CSS ingeladen worden, je krijgt als gebruiker dus een basis ervaring. Wanneer je browser wel voldoet aan de test zal de javascript ingeladen worden en wordt de class

&quot;enhanced&quot; aan de HTML tag toegevoegd. Door deze class toe te voegen zal alle CSS met deze class ingeladen worden. Alle actie waar javascript voor vereist is zal binnen de &quot;enhanced&quot; class gemaakt moeten worden.

Doordat javascript niet wordt ingeladen in verouderde browsers zal deze hier niet trager van worden wat de gebruikservaring weer verbeterd.

Enkele voorbeelden van websites die progressive enhancement toepassen zijn:

[https://www.matuzo.at/blog/beauty-of-progressive-enhancement/](https://www.matuzo.at/blog/beauty-of-progressive-enhancement/)

[https://www.github.com/](https://www.github.com/)

Browse hiernaartoe in een verouderde browser of zet je javascript maar eens uit en je zal zien dat alles nog toegankelijk blijft voor een prettige gebruikers ervaring.

Zelf wil ik progressive enhancement toepassen op de feature om audio af te spelen, wanneer je de css en javascript uit zet kan je de audio afspelen via het ```<audio></audio>``` html element. Wanneer je de CSS inschakelt zal dit element mooi gestyled worden. wanneer je de javascript inschakelt zal de audio vanuit de Spotify API ingeladen worden in plaats van dat deze lokaal wordt afgespeeld.

Progressive enhancement is dus zo belangrijk omdat het openheid en stabiliteit creëert voor je gebruikers. Gebruikers die geen javascript willen gebruiken kunnen nog steeds gebruik maken van jouw website zonder hier hinder van te ondervinden. Wanneer je browser verouderd is zal de website nog steeds werken voor je browser ondanks in een minder verfijnde staat.

Kortom elke laag is weg te halen maar je basis blijft duidelijk en stabiel zodat je website voor iedereen toegankelijk is.

###  Bronnen

Abati, A. (2019, 11 oktober). _A quick introduction to progressive enhancement_. LogRocket Blog. https://blog.logrocket.com/a-quick-introduction-to-progressive-enhancement/

freeCodeCamp.org. (2018, 7 november). _What is Progressive Enhancement, and why it matters_. https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/

_GitHub: Where the world builds software_. (z.d.). GitHub. Geraadpleegd op 26 april 2021, van https://github.com/

Matuzovic, M. (2020, 28 april). _The beauty of progressive enhancement_. http://www.matuzo.at. https://www.matuzo.at/blog/beauty-of-progressive-enhancement/

Stewart, D. (2008, 7 oktober). _The Chocolatey Layers of Progressive Enhancement_ [Illustratie]. Understanding progressive enhancement. https://alistapart.com/article/understandingprogressiveenhancement/

Veroude, S. (2015, 18 mei). _Ontwikkelen met progressive enhancement · Fronteers_. frontjes.nl. https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement

# Week 2: Codeplan

Ik heb een codeplan opgesteld voor mijn _main.hbs_ pagina. Op deze pagina verschijnen gebruikers die je kan liken of disliken om zo mogelijk een match te krijgen. Ik wil progressive enhancement toepassen op de feature om muziek af te spelen.

### Stap 1: Alleen HTML

in deze schets geef ik weer hoe de main pagina er uit zal zien met alleen html, het klopt dat dit lelijk is maar alle content die nodig staat op de pagina waardoor deze nog steeds bruikbaar is. Ik zal nog moeten uitvinden of het mogelijk is om met alleen helm doormiddel van een button muziek af te kunnen spelen of dat hier een _<audio>_ tag voor nodig is.

<img src="https://github.com/joeriBouwman25/CMD-Project-Tech-2021/blob/main/public/images/wiki/codeplan%20html.jpeg" width="300">

### Stap 2: HTML + CSS

In deze schets geef ik aan hoe de elementen gepositioneerd worden en welke belangrijkste CSS waardes worden toe gevoegd, zoals _flex_ en _width/height_.

<img src="https://github.com/joeriBouwman25/CMD-Project-Tech-2021/blob/main/public/images/wiki/codeplan%20css.jpeg" width="300">

### Stap 3: HTML + CSS + JS

<img src="https://github.com/joeriBouwman25/CMD-Project-Tech-2021/blob/main/public/images/wiki/codeplan%20js.jpeg" width="300">

In deze schets laat ik zien wat de Javascript toevoegt aan de pagina en zo voor de gebruiker optimaal zal werken.

# Week 3: Scope & Context

## Scope

Scope wordt binnen javascript gebruikt en kan het beste in twee niveaus worden uitgelegd om het concept beter te begrijpen. 

De twee niveaus van scope zijn:

-       Global Scope

-       Local Scope

Beide niveaus vertegenwoordigen hetzelfde maar worden vanuit een andere hoek benadert. Allereerst gaan we kijken naar Global scope.

Een variabele kan global worden gedefinieerd. Dit houdt in dat een bepaalde variabele in de gehele code benadert kan worden, dit kan dus zowel binnen een functie als buiten een functie.

Een variabele heeft een global scope als deze buiten een functie wordt gedefinieerd (meestal boven aan de in de code). Wanneer binnen een functie dezelfde naam voor een variabele wordt gebruikt als je globale variabele zal hier geen probleem ontstaan. 

Local Scope houdt in dat een variabele die je definieerd binnen een functie ook alleen binnen deze functie benadert kan worden.

Dit wordt duidelijker in het volgende voorbeeld:
```
Let voorbeeld = "global scope"
Console.log(voorbeeld);                     //print global scope

Function globalScope () {
   Let voorbeeld = "iets anders"
   Let voorbeeld2= " local scope"

   Console.log(voorbeeld);                 // print iets anders
   Console.log(voorbeeld2);                // print local scope
}

Console.log(voorbeeld);                    // print global scope
Console.log(voorbeeld2);                   // print undefined

globalScope()
```
Zoals je ziet wordt *Let voorbeeld* twee keer gedefinieerd en drie keer aangeroepen. De eerste keer is globaal, de tweede keer is local binnen de functie, wanneer *let voorbeeld *binnen die functie wordt aangeroepen zal het de waarde krijgen die binnen de functie is bepaald. Daarbuiten zal *let voorbeeld* de waarde krijgen die globaal is bepaald.

De reden dat de tweede console.log(voorbeeld2) undefined teruggeeft en niet variabele *voorbeeld2* komt omdat die variabele een local scope heeft. Je zou kunnen zeggen dat de variabele binnen de *"{ }"* gevangen wordt gehouden. De variabele is alleen benaderbaar binnen de *{ }* van de functie.

Local scope kan weer in twee delen opgesplitst worden namelijk function scope en block scope. Block scope is een nieuw concept die in javascript ES6 werd geïntroduceerd.

Function scope is zoals ik net al zei dat een variabele gedeclareerd in een functie local wordt aan deze functie en dus alleen binnen de *{}* van de functie benaderd kan worden. 

Block scope is het gebied tussen de *{}* van bijvoorbeeld een *if/else* statement of een *for loop*

Met de komst van ES6 kwam er naast block scope ook de benamingen *Const* en *Let* om variabele mee te definiëren deze benamingen worden gebruikt binnen block scopes. 

Het verschil tussen *let*, *const* en *var* is als volgt:

*const* is een constante variabele en gebruik je wanneer de variabele niet opnieuw gedefinieerd hoeft te worden. In tegenstelling tot *Const* gebruik je *Let* wanneer je wel een variabele opnieuw moet definiëren, hier zou je ook *var* voor kunnen gebruiken maar de reden dat *let* een sterkere optie is, is dat *let* een block scope heeft.

In dit voorbeeld zie je wat ik bedoel:
```
let voorbeeld = "dit is een voorbeeld"

if(true){
   let voorbeeld = "function scope"
   Console.log(voorbeeld)                         //print function scope
}

Console.log(voorbeeld)                           // dit is een voorbeeld
```
Stel nou dat ik in plaats van *let*, *var* had gebruikt dan had de tweede console.log() *function scope* geprint omdat de *var* in de functie wordt overschreven. Dit maakt *var*, wat de oude manier van definiëren is, de zwakste optie van de drie waarbij het snelst errors kunnen optreden.

Het verschil tussen local en global scope is dus dat local alleen binnen de { } van zijn functie of block kan worden gebruikt en global overal in de code en binnen functies overschreven kan worden. Afhankelijk of je Let, Const of Var gebruikt kunnen gedefinieerde variabele wel of niet worden overschreven.

## Context

Waar Scope gebaseerd is op functions is context juist gebaseerd op Objects. Zoals hierboven al uitgelegd kan een variabele verschillende scopes hebben. We gaan nu kijken naar Context,

Context heeft altijd de waarde van het woord *"this"*. De waarde van *this* wordt bepaald door waar het wordt aangeroepen.

Als *this* global wordt aangeroepen zal het volledige *window object* worden teruggegeven, wat er als volgt uit ziet:

<img src="https://github.com/joeriBouwman25/CMD-Project-Tech-2021/blob/main/public/images/wiki/window%20object.png" width=600>

Je krijgt een lang en complex object terug die de window beschrijft. Maar wat nou als we this ergens anders dan global aanroepen? Als we this binnen de context van een object aanroepen zal het object teruggegeven worden zoals in het volgende voorbeeld:
```
const contextObject ={
   newObject (){
      return this;
   },
   tweedeObject (){
      return "ik ben de tweede key"
   }
}
Object.newObject()
```
We creëren dus een nieuw object die we *contextObject* noemen, als we de method *newObject* aanroepen wordt het *contextObject* teruggegeven net zoals we de gehele window opvroegen.

Als we this dus in de context van een object aanroepen wordt het hele object teruggegeven

In javascript gebruiken we classes die delen van een object aangeven die dezelfde properties hebben ook al zijn de waardes van die properties verschillend. Bijvoorbeeld een *telefoon* object. Elke telefoon heeft een scherm, besturingssysteem en afmetingen maar deze kunnen wel van elkaar verschillen.

In het volgende voorbeeld wordt this in de context van een van de delen van *contextObject* aangeroepen:
```
Class contextObject {
   Constructor(apple, ios) {
      This.apple = brand;
      This.ios = operator;
   }
   whichPhone() {
      return this;
   }
   secondInstance() {
      return "nothing happening here"
   }
}
Let contextObject = new contextObject('samsung', 'android');

contextObject.whichPhone();        

//returns => contextObject{ brand: 'samsung', operator: 'android' }
```
Je ziet dus in dit voorbeeld dat alleen het deel *whichPhone()* omdat alleen deze specifieke instance wordt aangeroepen in *contextObject *ongeacht hoeveel instances dit object heeft.

Context gaat dus over objecten en wordt door middel van het kernwoord *this *ingezet. *This* heeft dus altijd de context van het Object waar binnen het wordt aangeroepen of het deel van de het object waarbinnen het wordt aangeroepen.

### Bronnen

Engel, D. (2019, 11 juni). *Scope vs. Context in JavaScript - Better Programming*. Medium. https://betterprogramming.pub/scope-vs-context-in-javascript-b31818f58558

Morr, R. (2016, 14 november). Understanding Scope And Context In JavaScript. Modern Web. https://modernweb.com/understanding-scope-and-context-in-javascript/

Tsai, M. (2018, 27 november). *JavaScript: Introduction to Scope (function scope, block scope)*. DEV Community. https://dev.to/sandy8111112004/javascript-introduction-to-scope-function-scope-block-scope-d11

Tsai, M. (2021, 22 februari). *JavaScript: var, let, const*. DEV Community. https://dev.to/sandy8111112004/javascript-var-let-const-41he

# Week 4: Hoisting & Closure

## Hoisting

In javascript kan een element gebruikt worden voor deze gedeclareerd is. Dit komt door het javascript principe *Hoisting*. Hoisting is standaard gedrag van javascript waarbij alle variabele die gedeclareerd worden automatisch bovenaan in de scope gezet worden. (Dit kan zowel global, local of block zijn)

De volgende twee stukjes code zijn een voorbeeld van Hoisting

**Voorbeeld 1:**
```
x = 5;              // Definieer x als 5

console.log(x)      // print 5

var x;              // Declareer x
```
**Voorbeeld 2:**
```
var x;              // Declareer x
x = 5;              // Definieer x als 5

console.log(x)      // print 5
```
Je ziet dat beide stukjes code dezelfde waarde geven in de console.log. Dit komt door Hoisting. Zoals ik net al zei is Hoisiting standaard gedrag van javascript waarin gedeclareerde variabelen boven aan in hun scope gezet worden. Bij voorbeeld 1 wordt "*var x;" * (de regel waar de var wordt gedeclareerd) dus boven aan in de scope gezet waardoor je de volgende code krijgt:

**Voorbeeld 1 na Hoisting**
```
var x;             // Declareer x\
x = 5;             // Definieer x als 5

console.log(x)     // print 5
```
Als je goed oplet zie je dat voorbeeld 1 nu hetzelfde als voorbeeld 2 gestructureerd is. Door Hoisting krijg je dus bij beide voorbeelden dezelfde uitkomst.

Hoisting is niet van toepassing op variabele die al geïnitialiseerd zijn maar alleen op gedeclareerde variabele. De volgende twee voorbeelden zullen een verschillend resultaat geven.

**Voorbeeld 1**
```
Var x = "voorbeeld1";
Var y = "voorbeeld2";

Console.log(x + "en " + y)        // print voorbeeld1 en voorbeeld 2
```
**Voorbeeld 2**
```
Var x = "voorbeeld 1";

Console.log(x + "en " + y)        // print voorbeeld1 en undefined

Var y = "voorbeeld2"
```
Voorbeeld 2 geeft undefined terug voor *var y* dit komt omdat hoisting dus alleen op toepassing is van declaraties en niet op initialisatie's. Wat er gebeurt in voorbeeld 2 is dat alleen een deel van *var y = 7; *bovenaan in de scope wordt gezet, namelijk *var y*, omdat dit het stuk is dat wordt gedeclareerd. 

*Var y* wordt dus naar boven gehoist. Hetgeïnitialiseerde deel (*= 7*) blijft beneden in de scope waardoor *var y* wordt gedeclareerd voor deze wordt gebruikt maar niet wordt geïnitialiseerd voor deze wordt gebruikt.

In de bovenstaande voorbeelden gebruik ik *var* om mijn variabele mee te declareren. Hoisting werkt weer net wat anders voor de keywords *let* en *const*

Bij *let* en *const* worden de variabele ook door het principe van hoisting boven in het block gezet maar deze worden nog niet geïnitialiseerd. Dit houdt in dat de code weet dat de variabele er staat maar nog niet gebruikt kan worden tot deze is gedeclareerd. 

Bij *let* zal je een *ReferenceError* krijgen wanneer je de variabele gebruikt voor deze is gedeclareerd. 
```
X= 5;
Let x;

Console.log(x)  // print    referenceError: cannot acces uninitialized variable
```
Wanneer je *const* gebruikt voor deze gedeclareerd is zal je een *SyntaxError* krijgen en de code zal überhaupt niet uitgevoerd worden.
```
X = 5
Const x;

Console.log(x) // print 
```
In de console zal niks geprint worden omdat de code niet uitvoerbaar is.

Hoisting is dus een standaard principe van javascript die ervoor zorgt dat variabele die gedeclareerd worden nadat ze zijn geïnitialiseerd bovenaan de scope worden gezet zodat deze gebruikt kunnen worden door javascript. Om bugs en errors tegen te gaan is het handig om jezelf aan te leren variabele altijd boven aan in de scope te declareren.


# Closures

Closure maakt het mogelijk om in een functie prive variabele te hebben die wordt beschermd door de scope van de functie. Om de term zo plat mogelijk te slaan is closure een onderdeel van javascript waarbij de binnenste functie de variabele van de buitenste functie kan benaderen. Ofwel een *scope chain.*

Closure heeft drie scope chains:

-       Hij kan zijn eigen scope benaderen dus binnen zijn eigen *{ }*

-       Hij kan de variabele van de buitenste functies benaderen

-       Hij kan global variabele benaderen

Ik wil closure verduidelijken aan de hand van het volgende voorbeeld:
```
function buiten() {   
   var b = 10;
   function binnen() {
      var a = 20;
      console.log(a+b);
   }
   return binnen;
}

var x = buiten()
```
In het voorbeeld heb je twee functies de *function buiten* is de buitenste functie en initialiseerd var b als 10. Binnen *function buiten()* zit *function binnen()* genest en tot slot wordt *binnen* gereturned

De tweede functie in het voorbeeld is *function binnen()* die in de buitenste functie genest zit. *Function binnen()* initialiseerd var a als 20 en roept de console.log aan om a+b te printen. De binnen functie roept dus zijn eigen var a aan. Op de regel van return wordt functie binnen als object teruggeven en niet uit gevoerd omdat er geen () worden gebruikt. Var x is dus functie binnen. Wanneer x() wordt geschreven zal de binnen functie uitgevoerd worden.

Wat belangrijk is dat de variabele alleen bestaan wanneer de functies worden aangeroepen, dus zodra *function buiten*() bezig is bestaat *var b*. zodra de functie klaar is met zijn taken stopt *var b* te bestaan totdat de functie opnieuw wordt aangeroepen en dit kleine proces opnieuw begint. Dit principe is belangrijk om te snappen, voordat we aan closures beginnen. Als we het voorbeeld van hierboven nu uitbreiden zal het principe duidelijker worden:
```
function buiten() {
   
   var b = 10;**
   function binnen() {
      var a = 20;
      console.log(a+b);
   }
   return binnen;
}

var X = buiten();
var Y = buiten();

X(); // X() eerste keer aangeroepen
X(); // X() tweede keer aangeroepen
Y(); // Y() eerste keer aangeroepen
```
Zoals net al gezegd, als we x() en y() aanroepen voeren we eigenlijk functie binnen() uit. Hier is wat er dan gebeurt:

-       Variabele *a* wordt gemaakt en wordt geinitialiseerd als 20

-       Console.log(a+b) gaat opzoek naar a en b.

-       B staat in de buitenste functie die al is afgelopen, b bestaat dus niet meer in de buitenste functie. Javascript pakt dit op door middel van closures.

Doordat javascript gebruik maakt van closures kan de binnenste functie variabele benaderen van de buitenste functies (enclosing functions). De binnenste functie bewaard de scope chain van de enclosing functies wanneer de enclosing function uitgevoerd wordt, in dit geval onze *buiten()* functie.

Op deze manier kunnen de variabele in de enclosing functions dus benaderd worden.

Als we dan terug gaan naar ons voorbeeld heeft de binnenste functie de waarde van var b bewaard toen functie *buiten()*werd uitgevoerd en b=10 bleef bewaren (closure it)

De functie refereert nu a zijn scope chain en ziet dat b bewaard is in zijn scope chain, javascript kan nu dus *console.log(a+b)* uitvoeren omdat hij zowel de waarde van *a* als *b* kent.

Closures zijn handig bij het instellen van een counter in je code, we gaan weer uit van ons voorbeeld en passen die iets aan om verder te demonstreren hoe closure werkt.
```
function buiten() {

   var b = 10;
   function binnen() {
      var a = 20;
      console.log("a= "+ a + "b= " + b);
      a++;
      b++;
   }
   return binnen;
}

var X = outer();
var Y = outer();

X();  //print  a=20 b=10
X(); // print  a=20 b=11
Y(); // print  a=20 b=10
```
Je ziet dat de waarde van a steeds 20 blijft ondanks dat we aangeven dat a++ moet.  De waarde van b gaat wel ++ elke keer dat we de functie als x aanroepen.

Dit komt omdat als we het voorbeeld opdelen het volgende gebeurt:

1^e^ keer aangeroepen: 

-       var b wordt in de buitenste functie aangemaakt en gedefinieerd als 10. 

-       Binnenste functie wordt uitgevoerd en haalt var b op uit de closure van de scope chain. 

-       Var a wordt aangemaakt en gedefinieerd als 20. 

-       Console.log print: // a= 20 b=10

-       a++ en b++

2^e^ keer aangeroepen: 

-       var b wordt in de buitenste functie aangemaakt en gedefinieerd als 10. 

-       Binnenste functie wordt uitgevoerd en haalt var b op uit de closure van de scope chain, var b is nu 11 omdat de waarde bij de eerste keer ++ ging. 

-       Var a wordt aangemaakt en gedefinieerd als 20, doordat var niet in een closure zit heeft de ++ geen effect wanneer deze een tweede keer wordt aangeroepen en blijft dus 20.

-       Console.log print // a=20 b=11

-       a++ en b++

3e keer wordt functie buiten aangeroepen via y (de eerste keer dus via deze variabele):

-       Var b wordt in de buitenste functie aangemaakt en gedefinieerd als 10. 

-       Binnenste functie wordt uitgevoerd en haalt var b op uit de closure van de scope chain

-       Var a wordt aangemaakt en gedefinieerd als 20

-       Console.log print // a=20 b=10

-       a++ en b++

closure is een principe die lastig te begrijpen kan zijn, het belangrijkste om te onthouden is dat variabele in een functie alleen bestaan als de functie wordt uitgevoerd. Wanneer je een functie binnen een andere functie hebt kan de binnenste functie doormiddel van scope chain de variabele in de buitenste functie benaderen. Javascript heeft namelijk deze variabele enclosed in de scope chain. Met andere woorden de variabele is veilig gesteld in de scope chained en niet vernietigd toen de buitenste functie afgelopen was.


### Bronnen

*JavaScript Function Closures*. (z.d.). W3schools.Com. Geraadpleegd op 13 mei 2021, van https://www.w3schools.com/js/js_function_closures.asp

*JavaScript Hoisting*. (z.d.). W3schools.Com. Geraadpleegd op 13 mei 2021, van https://www.w3schools.com/js/js_hoisting.asp

Pavlutin, D. (2021, 25 maart). *A Simple Explanation of JavaScript Closures*. Dmitri Pavlutin Blog. https://dmitripavlutin.com/simple-explanation-of-javascript-closures/

Ram, P. (2019, 29 augustus). *A simple guide to help you understand closures in JavaScript*. Medium. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4
