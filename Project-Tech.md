# Week 1

## Choosing a subject to match people on.

I would like to make a matching application that will connect people with the same taste of music so they can share and discover new songs and artists. I chose this specific idea for matching because of my interest in music. It makes me happy when I discover new music, with a matching application based on music it makes it a lot easier to discover new music and artists. I would like to work with the Spotify API to add songs and make playlist with songs from your matches.

### Concept.
The main idea for my matching application is to match people based on their musical taste. In this matching application you need to fill in your musical taste and (optional) the music genre you're looking for. you can add up to four songs in your personal profile. These songs can be changed in your preferences. when searching for matches you will see the (max) four songs of other people. I've you're interested in the songs you can like that person. When the person also likes you, you will get a match with this person. your songs will be added to the personal Spotify playlist of your match and vise versa. Eventually your playlist will keep on growing when you've got more matches.  

### Making Job stories and choosing a feature to work on.
I wrote 5 job stories to get a better idea of my concept and what kind of feature i will be making. i made a requirement list for every job story.


**Job story 1**

When I am looking for someone, I want to be able to find them based on the music I like, so that when i've got a match with a person we can make the same music.

**Requirement list**

*  Ability to enter my own musical interests
*  ability to Filter interests
*  “genres” of interests
*  Search function
*  Matching by interests
* Spotify API

**Job story 2**

When I create a profile on a matching application, I want to be able to indicate my preferences, so that the application works according to my wishes.

**Requirement list**

*  Ability to adjust settings
*  Changing the layout
*  Changing the language
*  Changing theme colors
*  Privacy preferences?
*  Preference can indicate which age will be matched
*  Save preferences in database so that the changes remain applicable
* Changing personal Spotify songs

**Job Story 3**

When I have a match, I want to get their favorite songs merched with my favorite songs in a personal Spotify playlist , so that I can form an Spotify playlist based on my matches

**Requirement list**

*  List in which matches are kept
*  Favorites button for favorite matches
*  Spotify Account
*  Possibility to make a match
*  Save matches in database
*  Give Feedback when you and someone are a match
*  Spotify API
*  Option to safe songs in playlist
*  Option to listen to songs

**Job Story 4**

When I open the matching application, I want to be able to create an account with my own username and password and also my own preferences, so that only I can access my account.

**Requirement list**

*  Login screen
*  Username that is stored in database for verification
*  Secure password that is stored in database
*  Indicate preferences in the registration process
*  .env file
*  Filter by preferences

**Job Story 5**

When there is no connection or abusive behaviour with my match, I want to be able to remove it from my profile, so that I only have matches with which i have a good connection.

**Requirement list*

*  Ability to remove matches from database
*  If the match has been deleted it should not be possible to match with that person again
*  List of matches
*  Warning for the person to be permanently deleted
*  Dislike button?

### Feature.
After making the job stories it became clear to me that i want to work on the third job story:
"When I have a match, I want to get their favorite songs merched with my favorite songs in a personal Spotify playlist , so that I can form an Spotify playlist based on my matches"

I chose for this specific feature because i would like to learn how to work with the Spotify API, i also chose this job story to keep this project interested for myself. By creating playlists based on matching you can get interesting music playlist. these playlists can be shared with your matches or friends. Music is a great way to break the ice with a match and I would like to make that happen in a matching application.

###  Wireframe

I've made some rough wireframes for my feature which contain the main screen (looking for matches), the login screen (for my feature I will fake this screen and will just include it for the flow of the application)and an matching screen when a match occurs.

####  login Wireframe
![wireframe 1](https://raw.githubusercontent.com/joeriBouwman25/CMD-Project-Tech-2021/main/images/Wireframe%20-%20login%20scherm.jpeg)
####  Main Wireframe
![main wireframe](https://github.com/joeriBouwman25/CMD-Project-Tech-2021/blob/main/images/Wireframe%20-%20main%20scherm.jpeg)
####  Match Wireframe
![Match Wireframe](https://github.com/joeriBouwman25/CMD-Project-Tech-2021/blob/main/images/wireframe%20-%20match%20scherm.jpeg)