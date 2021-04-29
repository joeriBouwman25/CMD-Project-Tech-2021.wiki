# Eloquent JavaScript samenvattingen

## **Hoofdstuk 4:** _ **Data Structures: Objects and Arrays** _

In JavaScript zijn datastructuren opgebouwd uit de volgende onderdelen: _Strings, Boleans_ en _nummers._ Veel soorten informatie hebben meer dan alleen een onderdeel nodig om te functioneren. Hiervoor gebruiken we _Objects_ waarin we waardes groeperen om zo complexere datastructuren te kunnen maken.

Om een grote bundel aan data te presenteren moet hier een goede manier voor gevonden worden. Zo kun je met javascript data die waardes in volgorde bevatten opslaan in een _Array_. Een _array_ wordt altijd tussen **[]** genoteerd. Om een waarde in de array op te zoeken gebruik je ook **[]. Let op de index begint altijd bij 0.**

Bijna elke waarde heeft bepaalde _properties_ binnen javascript die we kunnen benaderen. Denk hier bijvoorbeeld aan _.length_. Uitzonderingen zijn _undefind_ en _null_ deze waardes hebben geen properties.

De twee meest gebruikelijke manieren om properties te benaderen zijn via **.** of **[].** (_value.x_ – _value[x]_)

Je gebruikt een van de twee afhankelijk van de waarde van data.

Properties kunnen functies bevatten. Deze worden _methods_ genoemd. Een voorbeeld hiervan:

_let array =[];_

_array.push(4);_

Arrays zijn niet altijd handig om reeksen in op te slaan, daarom gebruiken we ook _objects_. Een object verzameld verschillende waardes en maakt hier een nieuwe waarde van. _Vb:_

_Let object = {_

_String: &quot;voorbeeld&quot;,_

_Boolean: true,_

_Array: [&quot;dit&quot;, &quot;is&quot;, &quot;een&quot;, &quot;voorbeeld&quot;]_

_}_

De lijst met proporties scheidt je doormiddel van een komma na de property.

Objects kunnen inhoudelijk hetzelfde zijn maar toch anders van elkaar zijn. _Vb:_

_Let object1={value: 10}_

_Let object2=object1;_

_Console.log(object1==object2)_

_// resulteert in false omdat inhoud zelfde is maar de &quot;buitenlaag&quot; anders is._

Datastructuren zijn dus opgebouwd uit stukken informatie, deze informatie is te combineren waardoor sterkere structuren ontstaan. Elk stuk informatie heeft weer properties die benadert kunnen worden met methods om zo data toe te voegen, uit te lezen of aan te passen.

#

## **Hoofdstuk 13:** _ **Javascript and the browser** _

Een browser is de omgeving waarin javascript leeft en werkt.

Het toepassen van het idee om computers van over de hele wereld met elkaar in verbinding te stellen is wat wij noemen het internet. Een computer gebruikt dit netwerk om stukjes informatie naar een andere computer te sturen. Belangrijk hierbij is dat beide computers weten waar de informatie voor bedoeld is.

Hier wordt een _network protocol_ voor gebruikt. Het _Hypertext Transfer Protocol (HTTP)_ wordt gebruikt om webpagina&#39;s, teksten of foto&#39;s te verkrijgen. Een _request_ voor dit protocol begint altijd met _GET /index.html HTTP/1.1_

Deze protocollen zijn bijna allemaal op _Transmission Control Protocol (TCP)_ gebouwd.

Dit werkt als volgt, de ene computer heeft de status _listening_ tot een andere computer er tegen praat. Belangrijk is dat beide computers op dezelfde _port_ met elkaar communiceren. De _listening_ computer is de server en de _connecting_ computer is de _client._

Het _wereldwijde web_ is een stelsel van protocollen en formats waardoor we een webpagina in een browser kunnen bezoeken, je hoeft hier alleen maar voor te _listening_ op port80.

Elk document op het web is genaamd door een _uniform resource locator (URL)._

_http://eloquentjavascript.net/13\_browser.html_

_| | | | |_

_protocol server path_

alles dat verbonden is met internet krijgt een _IP Adress_ dat gebruikt kan worden om te communiceren met dat adres. Deze reeks getallen is lastig onthouden dus daarom kan je een domeinnaam gebruiken voor je IP adress.

Webpaginas gebruiken _Hypertext Markup Language_ als format en is opgebouwd uit tekst en _tags_. _Tags_ geven structuur aan de tekst door de tekst te omschrijven als bijvoorbeeld een paragraaf.

Niet alle webpaginas zijn veilig, om dit te kunnen checken wordt _sandboxing_ gebruikt, waarin de pagina eerst in een veilige omgeving gecheckt wordt op malware.

Sinds eind 2000s kwamen Chrome, Safari en Firefox op als web browsers, deze browsers hadden een serieuze houding tegenover de standaarden van browsers waardoor er tegenwoordig veel minder _bugs_ en ongemakken in de browsers zitten.

#

## **Hoofdstuk 14:** _ **The document object model** _

Een HTML-pagina in je browser wordt door de browser opgebouwd in een model van de structuur van het document. Die structuur kan je live aanpassen wat betekend dat de browser veranderingen direct weergeeft. Deze structuur noemen we het _Document Object Model_ afgekort _DOM_.

Elk element (_nodes_)in de DOM kan weer sub elementen hebben (_children)_. De DOM wordt vaak gezien als _tree_ omdat deze een structuur aan taken heeft met verschillende nodes die weer children hebben (_leaves)_.

DOM is niet alleen voor javascript gebouwd maar werkt als een universeel model voor verschillende programeer talen. In javascript kan je door de _tree_ navigeren met propperties als _parentnode_ en _childnode_.

Nodes in de tree zoeken kan omslachtig zijn met de zonet genoemde propperties. Daarom kan je beter methods gebruiken zoals _getElementsByTagName(&quot;a&quot;)[0];_

Bijna alle data in de DOM kan aangepast worden. De vorm van de document tree kan aangepast worden door de parent-child relaties te veranderen. Ook kunnen nodes worden verwijderd of worden gemaakt.

Methods:

_replaceChild, insertBefore_

_document.createTextnode_

Je kan ook elementen vinden via _attributes_ hierbij kan je een eigen naam koppelen aan je element. Deze attributes zijn _class_ en _ID._

De browser is in staat om de structuur een layout te geven door middel van CSS. Hier wordt ook gekeken naar block en inline elements. Waarbij block elementen op een eigen nieuwe regel komen en inline elementen in de huidige regel worden gestopt.

Wanneer er meerdere style regels op een element zitten zal de meest recente als dominsnt worden gezien. Op deze manier is het ook mogelijk om styling te overschrijven.

Een document wordt dus opgebouwd in de browser aan de hand van de HTML-structuur echter kan de visualisatie van deze structuur worden beïnvloed door CSS. Met Javascript kunnen de style propporties weer worden gemanipuleerd.

#

## **Hoofdstuk 15:** _ **Handling events** _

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

#

## **Hoofdstuk 18:** _ **HTTP and forms** _

Het http-protocol probeert via een TCP-connectie op port 80 een website te openen.

Het is een wisselwerking tussen server en browser waarbij verschillende methods worden gebruikt zoals POST, GET, PUT en DELETE.

Dit wordt ook in _forms_ gebruikt. Wanneer je op de verzendknop drukt als de method GET is wordt de _form submitted_, de content van de _form_ wordt in een HTTP request verpakt. En de browser navigeert naar het resultaat van het request.

Als je een form hebt met een POST method wordt de request in plaats van de aan de URL aan de body van de request toegevoegd. Get requests worden gebruikt om informatie te krijgen zonder zij effecten aan de pagina. Voor het posten van een bericht of maken van een nieuw account wordt POST gebruikt.

De interface waarmee de browser request kan gebruiken wordt _Fetch_ genoemd. Bij het gebruik van fetch wordt een promise teruggegeven die een _response object_ bevat.

HTTP kan je het beste zien als een voertuig voor communicatie die je waarschijnlijk verbergt onder een abstracte laag code. Dit voertuig legt een lange afstand af en kan onderweg gehacked worden. Een veilige versie van het protocol is HTTPS waarbij de communicatie wordt encrypted.

Er zijn verschillende form types die HTML kan bevatten, de forms kunnen via HTTP worden opgevraagd, aangepast, geupdate, verwijderd of verzonden worden.

Dit kan zowel naar een lokale opslag verzonden worden of naar een online database toe worden gestuurd.
