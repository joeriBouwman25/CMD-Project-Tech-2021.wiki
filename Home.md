# Welcome to the CMD-Project-Tech-2021 wiki!

For the CMD course project Tech i am going to make an matching application that can match people on their preferences. This Wiki will guide you through my proces and explain how i proceeded in this project.

## Week 1:

### Choosing a subject to match people on.

I would like to make a matching application that will connect musicians with the same taste of music so they can form a band or just have a good jam. I chose this specific idea for matching because of my interest in music. Being a guitar player myself i know how hard it can be to find other musicians with the same music taste.

### Concept.
The main idea for my matching application is to match musicians with other musicians. In this matching application you need to fill in your musical taste and the instrument you're playing. You also need to mark what kind of music taste your looking for and you've got the option to search for musicians that play a specific instrument.   

### Making Job stories and choosing a feature to work on.
I wrote 5 job stories to get a better idea of my concept and what kind of feature i will be making. i made a requirement list for every job story.


**Job story 1**
When I am looking for someone, I want to be able to find them based on the same interests as me, so that I know for sure that I have at least 1 common ground as that person
**Requirement list**
* • Ability to enter my own musical interests
* • ability to Filter interests
* • “genres” of interests
* • Search function
* • Matching by interests

**Job story 2**
When I create a profile on a matching application, I want to be able to indicate my preferences, so that the application works according to my wishes.
**Requirement list**
* • Ability to adjust settings
* • Changing the layout
* • Changing the language
* • Changing theme colors
* • Privacy preferences?
* • Preference can indicate which age will be matched
* • Save preferences in database so that the changes remain applicable

**Job Story 3**
When I have a match, I want to be able to see my match in some kind of list, so that it can start a conversation with that person
**Requirement list**
* • List in which matches are kept
* • Favorites button for favorite matches
* • Chat function
* • Possibility to make a match
* • Save matches in database
* • Give Feedback when you and someone are a match

**Job Story 4**
When I open the matching application, I want to be able to create an account with my own username and password and also my own preferences, so that only I can access my account.
**Requirement list**
* • Login screen
* • Username that is stored in database for verification
* • Secure password that is stored in database
* • Indicate preferences in the registration process
* • .env file
* • Filter by preferences

**Job Story 5**
When there is no connection or abusive behaviour with my match, I want to be able to remove it from my profile, so that I only have matches with which i have a good connection.
**Requirement list*
* • Ability to remove matches from database
* • If the match has been deleted it should not be possible to match with that person again
* • List of matches
* • Warning for the person to be permanently deleted
* • Dislike button?

### Feature.
After making the job stories it became clear to me that i want to work on the fourth job story:
"When I open the matching application, I want to be able to create an account with my own username and password and also my own preferences, so that only I can access my account."

I chose for this specific feature because i would like to learn how i can ensure account data is kept safe, i also chose this job story to keep this project interested for myself. Making only a login feature sounds easy to me, to counter this i wil also include the profile setup in which preferences and personal info can be set up.