# Git strategie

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
Aan de hand van de emoji's kan ik in een opslag zien welk deel van mijn project is aangepast, dit helpt mij zelf om het project 
overzichtelijk te houden en een duidelijk onderscheidt in verschillende commits te behouden.

## Manier van committen
Wanneer in een aanpassing heb gedaan in mijn code, hoe klein ook commit ik deze met git zodat ik altijd op vorige versies van mijn code kan terugvallen, ik hanteer het mantra _commit early and often_. 
ik commit volgens de volgende drie stappen vanuit mijn commandline:
1. ```$ git add .``` // Hiermee zeg ik dat alle gedane veranderingen verzameld moeten worden
2. ```$ git commit -m "message" //Hiermee zet git de commit klaar met een bericht waarin je omschrijft wat je hebt verandert 
3. ```$ git push``` // wanneer je klaar bent met je werk voer je deze regel uit om alle commits naar github te pushen.

## Oeps
Helaas gaat niet altijd alles goed in het project, zo besloot ik halverwege het project dat ik het prettig vond om mijn wiki lokaal aan te passen en deze net zoals mijn code via de commandline naar git te pushen. helaas voor mij was ik vergeten dat ik ook nog online wat aanpassingen in mijn wiki had gemaakt die ik vervolgens met mijn lokale wiki overschreef omdat ik de wiki niet opnieuw gecloned had. De pagina over teksteditors is dus helaas twee keer geschreven...