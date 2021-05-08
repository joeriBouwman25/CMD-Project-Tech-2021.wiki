# Week 1: Bevindingen over Progressive enhancement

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

###  Bronnen

Abati, A. (2019, 11 oktober). _A quick introduction to progressive enhancement_. LogRocket Blog. https://blog.logrocket.com/a-quick-introduction-to-progressive-enhancement/

freeCodeCamp.org. (2018, 7 november). _What is Progressive Enhancement, and why it matters_. https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/

_GitHub: Where the world builds software_. (z.d.). GitHub. Geraadpleegd op 26 april 2021, van https://github.com/

Matuzovic, M. (2020, 28 april). _The beauty of progressive enhancement_. http://www.matuzo.at. https://www.matuzo.at/blog/beauty-of-progressive-enhancement/

Stewart, D. (2008, 7 oktober). _The Chocolatey Layers of Progressive Enhancement_ [Illustratie]. Understanding progressive enhancement. https://alistapart.com/article/understandingprogressiveenhancement/

Veroude, S. (2015, 18 mei). _Ontwikkelen met progressive enhancement · Fronteers_. frontjes.nl. https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement

#

# week 2: Codeplan

Ik heb een codeplan opgesteld voor mijn _main.hbs_ pagina. Op deze pagina verschijnen gebruikers die je kan liken of disliken om zo mogelijk een match te krijgen. Ik wil progressive enhancement toepassen op de feature om muziek af te spelen.

## Stap 1: Alleen HTML

in deze schets geef ik weer hoe de main pagina er uit zal zien met alleen html, het klopt dat dit lelijk is maar alle content die nodig staat op de pagina waardoor deze nog steeds bruikbaar is. Ik zal nog moeten uitvinden of het mogelijk is om met alleen helm doormiddel van een button muziek af te kunnen spelen of dat hier een _<audio>_ tag voor nodig is.

<img src="https://github.com/joeriBouwman25/CMD-Project-Tech-2021/blob/main/public/images/wiki/codeplan%20html.jpeg" width="400">

## Stap 2: HTML + CSS

In deze schets geef ik aan hoe de elementen gepositioneerd worden en welke belangrijkste CSS waardes worden toe gevoegd, zoals _flex_ en _width/height_.

<img src="https://github.com/joeriBouwman25/CMD-Project-Tech-2021/blob/main/public/images/wiki/codeplan%20css.jpeg" width="400">

## Stap 3: HTML + CSS + JS

<img src="https://github.com/joeriBouwman25/CMD-Project-Tech-2021/blob/main/public/images/wiki/codeplan%20js.jpeg" width="400">

In deze schets laat ik zien wat de Javascript toevoegt aan de pagina en zo voor de gebruiker optimaal zal werken.

