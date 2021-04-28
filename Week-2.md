# Project Tech

## Onderzoek naar Git strategieën 

Deze week heb ik onderzoek gedaan naar verschillende Git strategieën. Op basis van mijn ondervinding heb ik mijn strategie besloten.
Aangezien ik het eerste deel van het project aan een feature zal werken wil ik hier ook maar een branch voor gebruiken, namelijk de Main branch. Gezien ik voor de A1 als enige aan de feature werk kan ik mijn veranderingen committen naar de main zonder dat ik daarmee andermans werk sloop. Voor A2 wil ik afhankelijk van mijn team wel branches gebruiken om zo een overzichtelijke werkwijze te creëren voor het team zonder elkaar in de weg te zitten.

tot nu toe zette ik een korte omschrijving van mijn veranderingen wanneer ik commits maakte, dit blijf ik doen maar om de commits meer overzichtelijk te maken wil ik de commits in categorieën indelen. Deze categorieën zullen visueel gekenmerkt worden door een Emoji voorafgaand van het commit bericht. De indeling zal er als volgt uit zien:

* 👷🏻‍♂️: Aanpassingen aan structuur/format
* 🪲: Bug fixes
* 🌟: Nieuwe features
* 💥: Verwijderen
* 📝: Aanpassingen van Documenten
* 💅🏻: Aanpassingen aan styles (CSS)
* 🦧: Random test code
* 📈: Nieuwe dependencies
* 📉: Verwijderen van dependencies 
* 📄: Nieuw document
Aan de hand van de emoji's kan ik in een opslag zien welk deel van mijn project is aangepast, dit helpt mij zelf om het project overzichtelijk te houden en een duidelijk onderscheidt in verschillende commits te behouden.
 



# Backend

# Frontend

## Eloquent JavaScript samenvattingen

### **Hoofdstuk 15:** _ **Handling events** _

Vroeger werden inputs als _key presses_ in een wachtrij geplaatst die steeds werd gecheckt. Dit wordt _polling_ genoemd.

Een betere manier is het programma pas te laten reageren als er een event gebeurt. We gebruiken hier _handlers_ voor waarbij de browser luistert tot het event plaats vindt. De method die we hiervoor gebruiken is _.addEventListener()._ Wanneer je op een button clicked wordt er een event uitgevoerd. Wanneer op je de rest van de pagina clicked gebeurt dit niet.

Wanneer een event handler een functie activeert wordt er een argument meegegeven, namelijk het _event object_. Dit object bevat informatie over het event zoals welke muisknop ingedrukt wordt en wanneer deze wordt losgelaten.

Events worden van binnen naar buiten ge-_propagate_ wat betekend dat er eerst wordt gekeken naar de node waar het event gebeurt, naar de parents node naar de root van het document. Het volledige scherm komt als laatste als alle mogelijke handlers zijn geregistreerd. Met _stopPropagation_ voorkom je dat een click op een button binnen een ander klikbaar element beide elementen activeert. Hier kan je ook een _target_ voor gebruiken wat ervoor zorgt dat de handler direct naar de juiste node wordt getarget.

Een browser heeft van zichzelf ook al acties die plaats vinden bij het in toetsen of drukken van knoppen. Met de _preventDefault_ method voorkom je dat deze acties van de browser worden uitgevoerd wanneer je een event handler gebruikt. Gebruik dit alleen met een goede reden omdat je anders de verwachtingen van de gebruiker kan verpesten.

Verschillende vormen van events zijn:

_Key events:_ Toetsenbord

_Pointer events:_ volgt de beweging van je muis

_Click events_: registreert muis clicks

_Touch events:_ events voor touchscreen

_Scroll events:_ events voor scrollen op een pagina

_Load events:_ events die worden uitgevoerd als een pagina geladen is

_Focus events:_ events die worden uitgevoerd als iets gefocust is

Events kunnen worden uitgesteld met timers en _timeout functions_

### **Hoofdstuk 18:** _ **HTTP and forms** _

Het http-protocol probeert via een TCP-connectie op port 80 een website te openen.

Het is een wisselwerking tussen server en browser waarbij verschillende methods worden gebruikt zoals POST, GET, PUT en DELETE.

Dit wordt ook in _forms_ gebruikt. Wanneer je op de verzendknop drukt als de method GET is wordt de _form submitted_, de content van de _form_ wordt in een HTTP request verpakt. En de browser navigeert naar het resultaat van het request.

Als je een form hebt met een POST method wordt de request in plaats van de aan de URL aan de body van de request toegevoegd. Get requests worden gebruikt om informatie te krijgen zonder zij effecten aan de pagina. Voor het posten van een bericht of maken van een nieuw account wordt POST gebruikt.

De interface waarmee de browser request kan gebruiken wordt _Fetch_ genoemd. Bij het gebruik van fetch wordt een promise teruggegeven die een _response object_ bevat.

HTTP kan je het beste zien als een voertuig voor communicatie die je waarschijnlijk verbergt onder een abstracte laag code. Dit voertuig legt een lange afstand af en kan onderweg gehacked worden. Een veilige versie van het protocol is HTTPS waarbij de communicatie wordt encrypted.

Er zijn verschillende form types die HTML kan bevatten, de forms kunnen via HTTP worden opgevraagd, aangepast, geupdate, verwijderd of verzonden worden.

Dit kan zowel naar een lokale opslag verzonden worden of naar een online database toe worden gestuurd.