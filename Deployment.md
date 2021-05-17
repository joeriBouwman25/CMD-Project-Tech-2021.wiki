# Deployment

Om de applicatie online te zetten moet deze gedeployed worden, het is niet mogelijk om mijn code via bijvoorbeeld oege.io te uploaden omdat deze server alleen statische data kan weergeven. mijn app gebruikt dynamische data dus dit zal niet werken, om de app te deployen gebruk ik een PaaS (platform as a service) die er voor zorgt dat mijn app online komt te staan. En dus iedereen die de link naar de app heeft deze kan bezoeken en gebruiken.

De PaaS die ik heb gebruikt heb om mijn applicatie mee te deployen is Heroku. Ik heb gekozen voor Heroku omdat ik tijdens mijn studie vaker heb gehoord dat dit een prettige manier van deployen is, het was dus bij mij bekent. Ook koos ik voor heroku omdat ondanks je hier zelf wat meer voor moet instellen de applicatie service krachtig is en een fijne uitleg geeft van hoe het deployen werkt.

## Deployen via Heroku

#### Installeren

Ik heb dus gekozen voor Heroku, via hun site is er een prettig stappenplan te volgen hoe je jouw code moet deployen.
Als eerste moet je Heroku installeren in de terminal, dit doe je met de volgende code voor macOS ```$ brew install heroku/brew/heroku``` of de volgende code voor Windows ```sudo snap install heroku --classic```. Zelf werk ik met Mac dus zullende volgende stappen die ik beschrijf of macOS gericht zijn.

Nadat je Heroku hebt geïnstalleerd voer je de volgende code in de terminal uit ```$ heroku login```, je terminal vraagt je iets in te toetsen waarna je wordt doorverbonden naar de Heroku website om in te loggen of een account aan te maken. Hier doe je een van de twee om je account te kunnen verifiëren. 

Om Heroku te kunnen gebruiken moet je npm, git en node geïnstalleerd hebben, voor je verder gaat moet je voor elk controleren of je deze hebt door ```--version``` te doen voor elk van de drie. De Heroku Client is nu geïnstalleerd.

#### Deployen

Zorg dat je in de juiste folder zit van je project, in mijn geval is de root map "CMD-Project-Tech-21" en voer de volgende code uit ```$ heroku create //optioneel de naam van je project``` je project wordt nu gedeployed met een random naam of de naam die je je project hebt gegeven vanuit je locale git folder. om het deployen af te maken voer je de code ```$ git push heroku main``` uit.

#### Procfile

Nu de app is gedeployed zijn er nog een aantal stappen die je moet doorlopen om de app ook daadwerkelijk goed te laten werken. Allereerst moet er een _Procfile_ worden aangemaakt om aan te geven wat er uitgevoerd moet worden bij het openen van de app. Maak een nieuw text bestand en voer de volgende regel toe ```web: npm start``` je gebruikt het woord web om aan te geven om een procces te declaren. sla het text bestand op als ```Procfile``` dus zonder extentie achter de naam.

#### Scalen en Variabelen

Hierna dien je de app te scalen, de applicatie draait op _dyno's_ in mijn geval 1 die gratis is, de dyno's kunnen beter zijn van kwaliteit maar hier moet je dan voor betalen. om aan te geven dat je gebruik maakt van een dyno (je moet er tenminste 1 gebruiken) voer je de volgende code in ```$ heroku ps:scale web=1```.  Nu gaan we de variabelen definieren. Wanneer je gebruik maakt van gevoelige variabele zoals wachtwoorden dien je deze in een .env file te zetten, om bij deze variabele te komen met heroku dien je deze nogmaals te declareren. Met de volgende code in de command line kan je de benodigde variabele definieren ```$ heroku config:set naam van variabele in uppercase=waarde```
Bij mij ging het op dit moment mis omdat mijn mongoDB connection string een typefout had en ik de collection naam van de mongoDB var niet tussen quotes had ingevoerd, dit kon ik wijzigen met ```$ heroku config:unset naam van variabele in uppercase```. Om te checken waar de errors zitten gebruik je ```$ heroku logs --tail```. om alle geconfigureerde variabele te bekijken voer je ```$ heroku config``` uit.

#### lokaal draaien

De app is nu werkbaar en gedeployed, het is nog steeds mogelijk om de app locaal te draaien, je gebruikt hier de volgende code voor ```$ heroku local web``` wanneer je wijzigingen hebt aangebracht moet je de app opnieuw deployen om deze wijzigingen door te voeren dus via de volgende stappen:
1. ```$ git add .```
2. ```$ git commit -m "message"```
3. ```$ git push heroku main```
4. ```$ git heroku open_naam_van_project```

## Resultaat

Nadat ik mijn variabele goed in mijn Heroku config had gezet is het mogelijk om de app live te bekijken, dit kan via deze link:

www.my-music-match-25.heroku.com

Een aantal afbeeldingen laden nog niet helemaal goed, dit heeft te maken met dat er syntax errors ontstaan in hoofdletter gevoeligheid, deze typefouten zijn inmiddels verholpen en alles wordt correct ingeladen.