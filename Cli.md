# CommandLine

Net zoals je een text editor veel gebruikt, breng je ook veel tijd door in de Commandline. Het is dan ook prettig als de commandline een fijne plek is om in te werken, aangepast aan je eigen voorkeuren. Een aantal dingen die je kan aanpassen in je command line is kleur gebruik in de tekst, lettertype, achtergrond foto's/kleur, aliases (hier zo meer over) en de gebruikersnaam.
Een deel hier van is in de instellingen van de CLI zelf in te voeren, voor meer persoonlijke instellingen moet je code schrijven in e
je _.zshrc file_. Dit heb ik moeten doen om mijn PROMPT (gebruikersnaam) en aliases te kunnen instellen. De code van mijn .zshrc file ziet er als volgt uit:

``` 
#username
PROMPT='%*:%F{green}%~%f %F{magenta}%f% 🦧 '

# navigation aliases
alias tech="cd ~/documents/tech/cmd-project-tech-2021"

# This loads nvm
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  

# This loads nvm bash_completion
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"
```



#### Tekst Kleur
Mijn eigen command line heb ik zo ingesteld dat de tekst kleur in pastel geel is omdat ik deze zachte kleur prettig vind lezen. Dik gedrukte tekst is paars van kleur en als ik focus op text zal dit licht rood kleuren. deze kleuren heb ik gekozen omdat ze in contrast staan met het pastel geel en hierdoor duidelijk worden weergegeven. 

#### Gebruikersnaam
Mijn gebruikersnaam heb ik zo aangepast dat mijn computernaam niet meer zichtbaar is. In plaats hier van begint mijn gebruikersnaam met een _timestamp_; elke keer wanneer ik een nieuwe regel invoer in de command line zal de tijd van invoer worden weergegeven aan het begin van de gebruikersnaam. 

Na de timestamp wordt mijn huidige _path_ weergegeven, dit wordt weergegeven in felgroen zodat er onderscheidt is van de timestamp. Het Path dat wordt weergeven helpt mij om te zien in welke map ik aan het werk ben en hierdoor niet snel in een verkeerde map werk.


Mijn gebruikersnaam eindigt met een emoji van een orang-oetang (🦧) wat zeg nou zelf dat zijn toch leuke beesten. ik wordt er vrolijk van en er zit verder geen gedachte achter deze emoji buiten dat ik het gebruik als afsluiting van mijn gebruikers naam.

#### Achtergrond

Voor mijn achtergrond heb ik gekozen voor een inspirerende noorderlicht foto, ik heb hier voor gekozen omdat ik het rustgevend vind en er mooi uit vind zien, het is tenslotte naar mijn voorkeuren ingesteld. het is natuurlijk ook mogelijk om een effen kleur in te stellen mocht je dit prettig vinden.

#### Aliases

In de commandline kunnen aliases worden ingesteld zoals ik hierboven al benoemde. een Alias is een zelf ingestelde regel code die wordt gebruikt om handelingen makkelijker te maken. Voor mijn eigen commandline en mappen structuur moet ik de volgende regel invoeren om in mijn werkmap van dit project te komen:

_cd documents/tech/cmd-project-tech-2021_

opzicht niet gek veel om te typen maar wel een regel waar gauw type fouten kunnen insluipen. Daarom heb ik hier een alias voor ingesteld. 
in mijn .zsh_profile file heb ik ingesteld dat wanneer ik "tech" in type ik direct in de "cmd-project-tech-2021" map terecht kom en hier direct in kan werken. 

zo kun je aliases nog op veel meer manieren inzetten om je werk makkelijker te maken, zelf heb ik niet meer aliases ingesteld.

Mijn commandline ziet er nu als volgt uit 

<img src="https://github.com/joeriBouwman25/CMD-Project-Tech-2021/blob/main/public/images/wiki/screenshot%20CLI.png" width=700>