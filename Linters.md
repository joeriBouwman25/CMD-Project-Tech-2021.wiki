# Linters

Linters zijn er om syntax errors in de code weer gegeven aan de hand van je eigen instellingen en wordt gebruikt in text editors.
voor dit project gebruik ik ESLint die je als een extensie van VS code kan installeren. Zelf heb ik ESLint geïnstalleerd als devDependecy van dit project. 

## ESLint

Ik heb gekozen voor ESLint omdat ik de manier van configureren makkelijk en overzichtelijk vond, zelf stoor ik me minder snel aan kleine stijlfouten en vindt ik een te weide uitlijnen alleen maar verwarrend dan overzichtelijk. Omdat ik geen extreme formatting wou toepassen ben ik voor ESLint gegaan waarbij ik de simpele _ESLint:recomended_ kon gebruiken.

## Configuratie

Wanneer je in de terminal ```$ ESLint --init``` uitvoert krijg je een optie menu waarin je zelf kan instellen waar de linter op moet letten. Deze instellingen worden opgeslagen in een 'eslintrc.js' file.
Zo heb ik bij mezelf ingesteld dat elke keer dat ik " " gebruik dit automatisch verandert in ' ' zodra ik mijn pagina op sla. Ook zorgt mijn linter er voor dat er op de juiste manier wordt ingesprongen en alles juist is uitgelijnd. 
Mijn eslintrc.js file ziet er als volgt uit:
```
module.exports = {
    env: {
        browser: true,
        commonjs: true,
        es2021: true,
    },
    extends: ['wesbos'],
    rules: {
        'no-console': 2,
        'prettier/prettier': [
            'error',
            {
                trailingComma: 'es5',
                singleQuote: true,
                printWidth: 120,
                tabWidth: 4,
            },
        ],
    },
};
```

Ik gebruikte de instellingen van de wesbos npm package en heb zelf de tabwidth nog aangepast. Na een uur gebruik te hebben gemaakt van de wesbos package heb ik deze weer gedeïnstalleert omdat de linter naar mijn smaak te veel aanpaste en dit alleen maar in mijn nadeel werkte. 
daarna heb ik de ESLint:recomended geïnstalleerd die minder aanpaste maar wel syntax errors aangeeft en in mindere mate de code formateert.

## Formatter
in de oude code zie je dat het object bevat de key ```/prettier/prettier``` zodat de linter samenwerkt met de prettier package wat een formatter is. als het ware overschrijf ik de formatter instellingen in mijn linter instellingen.

## Settings

in mijn settings file heb ik met de volgende regel aangegeven dat de linter elke keer moet werken als ik de pagina op sla:
```
 "editor.formatOnSave": false,
    "[javascript]": {
    "editor.formatOnSave": true
    }
```
De eerste "editor.formatOnSave" staat op false zodat niet elke pagina wordt aangepast bij opslaan. De tweede "editor.formatOnSave" staat op true zodat alleen javascript pagina's worden aangepast.