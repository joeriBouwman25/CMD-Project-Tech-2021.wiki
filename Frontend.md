# Week 1: Bevindingen over Progressive Enhancement


## Progressive enhancement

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

if (&#39;querySelector&#39; in document) {
 // enhance the application
}

De code checkt of je op een verouderde of moderne browser werkt, wanneer je browser verouderd is zal alleen de HTML en CSS ingeladen worden, je krijgt als gebruiker dus een basis ervaring. Wanneer je browser wel voldoet aan de test zal de javascript ingeladen worden en wordt de class

&quot;enhanced&quot; aan de HTML tag toegevoegd. Door deze class toe te voegen zal alle CSS met deze class ingeladen worden. Alle actie waar javascript voor vereist is zal binnen de &quot;enhanced&quot; class gemaakt moeten worden.

Doordat javascript niet wordt ingeladen in verouderde browsers zal deze hier niet trager van worden wat de gebruikservaring weer verbeterd.

Enkele voorbeelden van websites die progressive enhancement toepassen zijn:

[https://www.matuzo.at/blog/beauty-of-progressive-enhancement/](https://www.matuzo.at/blog/beauty-of-progressive-enhancement/)

[https://www.github.com/](https://www.github.com/)

Browse hiernaartoe in een verouderde browser of zet je javascript maar eens uit en je zal zien dat alles nog toegankelijk blijft voor een prettige gebruikers ervaring.

Progressive enhancement is dus zo belangrijk omdat het openheid en stabiliteit creëert voor je gebruikers. Gebruikers die geen javascript willen gebruiken kunnen nog steeds gebruik maken van jouw website zonder hier hinder van te ondervinden. Wanneer je browser verouderd is zal de website nog steeds werken voor je browser ondanks in een minder verfijnde staat.

Kortom elke laag is weg te halen maar je basis blijft duidelijk en stabiel zodat je website voor iedereen toegankelijk is.

###Bronnen

Abati, A. (2019, 11 oktober). _A quick introduction to progressive enhancement_. LogRocket Blog. https://blog.logrocket.com/a-quick-introduction-to-progressive-enhancement/

freeCodeCamp.org. (2018, 7 november). _What is Progressive Enhancement, and why it matters_. https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/

_GitHub: Where the world builds software_. (z.d.). GitHub. Geraadpleegd op 26 april 2021, van https://github.com/

Matuzovic, M. (2020, 28 april). _The beauty of progressive enhancement_. http://www.matuzo.at. https://www.matuzo.at/blog/beauty-of-progressive-enhancement/

Stewart, D. (2008, 7 oktober). _The Chocolatey Layers of Progressive Enhancement_ [Illustratie]. Understanding progressive enhancement. https://alistapart.com/article/understandingprogressiveenhancement/

Veroude, S. (2015, 18 mei). _Ontwikkelen met progressive enhancement · Fronteers_. frontjes.nl. https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement

## Eloquent javascript samenvattingen

### **Hoofdstuk 4:** _ **Data Structures: Objects and Arrays** _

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

### **Hoofdstuk 13:** _ **Javascript and the browser** _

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

### **Hoofdstuk 14:** _ **The document object model** _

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