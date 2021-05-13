# Database

Voor My Music Match maak ik gebruik van een database. De database die ik gebruik is mongoDB door middel van het volgende stuk code maak ik verbinding met de mongoDB database:

```
MongoClient.connect(url, {useUnifiedTopology: true}, (err, client) => {
  if (err){
    console.log(err)
  }
  else{
    users = client.db(process.env.DB_NAME).collection('users')
  }
})
```

In de database heb je verschillende clusters waarin je verschillende collections kan aanmaken, deze collection bevatten weer verschillende documenten. Zelf gebruik ik maar een collection waarin alle informatie wordt opgeslagen, dit is collection 'users'. Collection 'users' is weer opgeslagen in een cluster met de naam 'MyMusicMatch'
wanneer de verbinding succesvol is gebruik ik de variabele 'users' om in de juiste collectie binnen de database te zoeken.

In de collection users worden alle gebruikers van mijn applicatie opgeslagen, gebruikers worden aan de database toegevoegd wanneer een profiel wordt aangemaakt. Elk user profiel is een object die uit de volgende onderdelen bestaat:

```
_id:       *ObjectID*
id:        *string*
name:      *string*
picture:   *string*
email:     *string*
age:       *string*
likes:     *array*
dislikes:  *array*
matches:   *array*
songs:     *array*
genres:    *array*
```

De arrays *likes, dislikes* en *matches* zijn lege arrays die gevuld worden zodra de gebruiker andere profielen liked of disliked. Wanneer de gebruiker een ander profiel liked of disliked zal het andere profiel als een object aan de like of dislike array worden toegevoegd. Als het andere profiel mijn profiel in zijn of haar like array heeft staan en ik like dat profiel ook dan zal mijn profiel aan het andere profiel's *matches array* worden toegevoegd en het andere profiel wordt aan mijn *matches array* toegevoegd.

De array songs is opgebouwd uit objects die informatie met betrekking tot je persoonlijke favoriete nummers bevatten. de objecten van songs zijn als volgt opgebouwd:

```
{
title:     *string*,
artist:    *string*,
albumArt:  *string*
}
```

De applicatie kijkt welke gebruiker momenteel ingelogd is en past daar de weergegeven data op aan zodat je niet twee keer dezelfde persoon kan tegenkomen en de favoriete nummers van jouw matches in je musiclist terecht komt.

