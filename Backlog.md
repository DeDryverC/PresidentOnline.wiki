### <u>Different users</u>
1. New users : they first have to accept cookies before
1. Non-connected users : can either play as a guest or login to their account or create one if they do not have one yet, or create one
1. Connected users : can either start a game, join one or disconnect from their account
1. Admin account : this account is restricted to the devs for tests and improvement purposes

### <u>Different user stories</u>


## US1 - As a user, I would like to have access to the home page of the website. <br>
This homepage is the main page of our website, it will be the page that a user use when he want to play a game, want to create a profile, see the stats of his profile or want to know the rules of our game

<details>
<summary>Détails</summary>


### Description: <br>
A user can be able to have access to a simple home page with any navigator<br><br>

### Validation Criteria: <br>
* A user can open the home page on a navigator (at the moment, in local)
* A user will be able to see every element of the page
* A user will be able to click on every clickable element of the page
* As a new user, when I access the website I want to be able to access the general conditions and privacy policy
* As a non connected user, when I access the website I want to see the home page and be able to connect or create an account
* As a non connected user, when I access the website I want to be able to connect as a guest
* As a connected user, when I access the website I want to have access to my profile in the profile section

</details>

***

## US2 - As a user, I would like to be able to play as a guest without creating an account

<details>
<summary>Détails</summary>

### Description :<br>
A user can be able to play on the website without creating an account, he will have a temporary account as a guest
### Validation Criteria: <br> 
* As a new user I want to be able to play some games without creating an account, I want to be able to play as a guest
* As a non-connected user, When I try to create or join a game I have to first log in as a guest to be able to play
* As a guest user I want to be able to create a lobby to play a game with my friends
* As a guest user I want to be able to join games by clicking on the lobbies
* As a guest user I want to be able to join games by entering the code my friends gave me
    
</details>

***

## US3 - As a user, I would like to create a game to invite my friends to play with me
<details>
<summary>Details</summary>

### Description :<br>
 If a user wants to play President with his friends, he can create and enter a new game lobby. When creating a new lobby, a window will pop up to confirm the lobby name and its visibility settings - whether private or public. Once the user has confirmed the creation of the game room, they will now enter inside. If the room visibility is set to private, a randomly generated code will appear inside the lobby, acting as the invite code.

### Validation criteria: <br>
* As a connected user (guest or not) when I click on the create lobby button I want to access the create lobby menu
* As a connected user creating lobby I want to be able to put the name I want for the lobby
* As a connected user creating lobby I want to be able to select the number of players in my game
* As a connected user creating lobby I want to be able to set the visibility of my lobby
* As a connected user when I click on the creation button in the lobby creation menu, I want the lobby to be displayed on my screen
* As a connected user owner of the lobby I want to see who is in my game
* As a connected user owner of the lobby I want to have a button to start the game
* As a connected user owner of the lobby I want to get the code of my lobby to give it to the people I want to play with
* As a connected user owner of the lobby, I want to be able to leave the lobby

</details>

***

## US4 - As a user, I would like to join a game with a code in order to play with some friends 
<details>
<summary>Détails</summary>

### Description :<br>
If a user want to play with some friends, the game room will have a unique code 
that will determine in which room the players are. If a user want to join his friends, he will just need to enter this code and press a button to 
join the room when his friends are 
<br><br>
### Validation criteria :<br>
This user story will be validated when:
* As a new or non connected user, when I try to join a game with a code I need to connect first to try to connect a lobby
* As a connected user, I want to be able to type the code in a text box to join a Lobby
* As a connected user, When I type the code and click on the enter button I want to join the Lobby
* As a connected user in the lobby, I want to be able to disconnect the lobby

</details>

***

## US5 - As a user, I would like to be able to find a game in order to play 
<details>
<summary>Détails</summary>

### Description : <br>
If u play online game, you know that a user need to find a game with other players if he wants to play a game.
So, every user will need to click on a button that will try to find 3 or more other players in order to create a game room with these players

### Validation criteria : 
* As a new or non connected user I want to see all the pending lobbies waiting for players, but when I click on it it tells me that I have to log in first 
* As a connected user I want to see the amount of players in the lobbies
* As a connected user, I want to see the maximum amount of players of the different lobbies
* As a connected user, when I click on the join button, I want to be able to join the game and I want the lobby displayed on my screen
* As a connected user, when I joined the lobby and it is displayed on my screen, I want to see every player of the lobby, and who is the owner
* As a connected user, when I am in a lobby, I want to be able to click on a button to disconnect the lobby
</details>

***

## US6 - As a user, I want to receive cards to play the game
<details>
<summary>Détails</summary>

### Developer 
CRUZ Gabrielle

### Description :<br>
A user need cards in order to play "President". Receiving cards is the first step to any card game, or else we wouldn't have anything to play with. So how can players receive cards at the start of every game/round? There are a few things we need in order to complete this user story:
- [ ] Generate a deck of cards.
- [ ] Shuffle the generated deck of cards.
- [ ] Distribute the cards to the players in the game at the start of every round.

> 6.1 - Generate a deck of cards.

Every game, the computer generates a new deck of cards for the players in their respective lobbies.

> 6.2 - Shuffle the generated deck of cards.

At the start of every round, the computer shuffles the newly generated deck a few times.

> 6.3 - Distribute the cards to the players in the game at the start of every round.

At the start of each round, the computer will distribute the randomized cards to the different players in the lobby.

<br>

### Validation Criteria: <br>
This user story will only be valid once the computer is able to generate, shuffle, and distribute a fresh deck of cards to the players in their game lobbies.

</details>

***

### US7 - As a user, I want to be able to pick the card I want to play and use it on the board, or pass [Cédric]
<details>
<summary>Details</summary>
<br>
## Description: 


The idea would be to have buttons to choose the action you want to do with your cards (obviously visible). 
The cards would be in the middle at the bottom of the window, and the choice buttons would be on each side, the "pass" button on the left side, with if possible an arrow sign like [this](https://img2.freepng.fr/20180417/ewe/kisspng-computer-icons-arrow-symbol-play-button-5ad5bee43c01f1.8835812015239574762458.jpg)

To the right of the cards, we will have a "draw" button which will allow the player to draw a card. 
To use the cards, if possible as soon as the player hovers his cursor over a card, it is displayed larger and a "use" button will be displayed if he can use the card (according to the rules of the game). 
Here is a diagram of how "draw, pass or play" works. 

If possible put a timer on the right of the 1m30 window, and if the player does not finish his turn within this allotted time, he will automatically skip his turn. The cards of other players will be displayed on the screen according to their order of passage according to the player, user (will be different on each screen).
<br><br>
## Critère de validation: <br>
This user story will be validated when a user will be able to :
* select a card
* When the card is hover, it will be displayed larger.
* Click on the button pass, and skip his turn.
* Click on draw and draw a card.
* Use a card and this card go to the card stack in the middle.
* Or cannot use a card that cannot be played with. (respect the rules)
* To see the hidden face cards of other players
* Have a timer that skips the turn as soon as it has finished counting down.

You need to work with backend developpers to do this task, because: 

During the action of "draw", the button will have to activate a request (which the user cannot reproduce himself) to the DB in order to give it a new card, the same for playing with a card, requests for deletion of card from the user's board and adding the card to the public deck so that all players can see the user's action. However, nothing will happen if the player decides to pass, and the token is sent to the next player.

</details>

***


### US8 - As a user, I want to be able to sign in on the website in order to have an account.

<details>
<summary>Détails</summary>
<br>
## Description :<br>
A user will have to complete a form with his informations. When it's done, he will click on a button that will send all these informations to our 
      database and will move the user to the log in page. <br><br>
## Critère de validation: <br>
    This user story will be validated when a user will be able to sign in
</details>

***

### US9 - As a user, I would like to log in on the website with my logs in order to enjoy the features of it
<details>
<summary>Détails</summary>
<br>
## Description :<br>
     A user will have access to a log in page. He will have to use his logs to log in to the website and be able to play
<br><br>
## Critère de validation: <br>
     This user story will be validated when a user will be able to log in to the website
</details>

***

### US10 - As a user, I would like to have an easy access to the rules of "President" in order to understand how to play
<details>
<summary>Détails</summary>
<br>
## Description :<br>
      If a user is a beginner, or just don't know the rules, he will need to have access to the rules before start playing
 <br><br>
## Critère de validation: <br>
      This user story is validated when a user has an access to a page containing the rules
</details>

***

### US11 - As a user, I want to view my statistics so I can see how I’ve improved [Gabrielle]
<details>
<summary>Détails</summary>
<br>
## Description :<br>
Statistics in a game is important, as it shows a summary/overview of all the games a user has played since joining. 
If the player does not have an account (i.e. they are just a guest), they cannot access their statistics.

Whenever a user views their profile page, they will be able to see a window with the following statistics:
- Username
- Their current level
- Total number of games played
- Wins
- Win Ratio (wins/games played)
- Average points per game

Username: this is the user's display/profile name

Current Level: this is the user's current level, acquired through an experience points level system

Total number of games: This is the number of games the user has officially played in their account

Wins: This is the number of games the user has won in their account

Win Ratio: This is the calculated ratio of user wins vs games played

Average points per game: at the end of each game, the system will display a ratio of cumulative points the user has gained for each game vs the number of games they have played

***
The user's statistics update after every game they play, except for their username. They can modify/change their username separately with an edit button.

**!!! IMPORTANT NOTE !!!**

The user statistics can only be viewed inside an official account, not as a guest. If the player is only a guest, he cannot have statistics.
<br><br>

### User Profile Page accessible if and when the user is logged in
![If it works](https://cdn.discordapp.com/attachments/806171418436829234/834081602115993610/maquette_profile.png)
## Critère de validation: <br>
This User Story will only be validated when the following conditions are met:
- Ensure that only players that have already registered can view their game statistics.
- The user can view the statistics section of their profile.
- The user can view their username in that section.
- The user can view their current game level.
- The user can view the total number of games they have played in their account.
- The user can view the total number of wins they have in their account.
- The user can view their wins to games played ratio.
- The user can view the average number of points they get for every game.
</details>

***
### US12 - As a user, I want to be able to see the history of my games [Andréas]

<details>
<summary>Détails</summary>

## Description :<br>
When a user will be connected to his account he will be able to access his history and to see the informations of every game played. 
<br><br>
The user will access to a page containing:
* As a guest user, when I want to see my statistics I can see it but when I disconnect I will not be able to see it again ever
* As a user I want to have access to a history button on the profile page
* As a user when I click on history button I want to be able to see an history of all games played
* As a user I want to be able to click on every game of the history to see a summary of the game, the summary will contains the name of the other players and their rank in the game, aswell as the date of the game.
* As a user who clicked on a game, I want to see the amount of players in that game, aswell a the position I finished and the date of the game

## Validation Criteria: <br>
This User Story will be considered validated when
- [x] The user has access to a history link while he is connected
- [ ] The user will be able to access his history from the link in the profile page
- [ ] The user will be able to see his own history on the history page
- [ ] The user will be able to access to every game information: the amount of players in that game, the position I finished and the date of the game


## Links with other user stories
US 11 - As a user I want to view my statistics so I can see how I've improved: Those user stories are linked because they are based on a request to the database.

## Model
![history model](http://image.noelshack.com/fichiers/2021/14/2/1617722081-maquette-historique.png)

</details>
***

### US13 - As a user, I want to be able to have a mailbox, in order to recieve all important informations directly in the home page to see them quickly.
<details>
<summary>Details</summary>
<br>
## Description :<br>
In order to receive important information quickly, you would need a mailbox, to receive news, information from administrators, but also to see the penalties that I received if I acted badly in the chat, etc. (if the US15 is finished.)
<br><br>
## Critère de validation: <br>
      This user story will be validated when a user will be able to open the mailbox, to see informations, and if there is any informations, a notification next to the mailbox logo.
</details>

***




### US14 - As a admin, I would like to have administration tools on the accounts of the members of the site. [Florian]
<details>
<summary>Details</summary>


* US13.1 - As a admin, I would like to have the option to delete a member's account in order to remove malicious people.

* US13.2 - As a admin, I would like to be able to see all the games that are in progress, so that I can moderate the games.

* US13.3 - As a admin, I would like to be able to enter invisible games, in order to punish dangerous or prohibited behavior.

* US13.4 - As a admin, I would like to have the possibility to see the history of the whole site, in order to better detect problems.

## Description : 

The administrator (or moderator) can have administration tools that will allow them to sanction malicious players. If they are disrespectfull, these players need sanctions. For exemple, they will be muted for some hours, or days. Or they can be banned for the game for one day, more days or forever, depend of the reason of the ban.
He will be able to manage games, or delete them if they are some problems

## Critère de validation: <br>
* Admin can mute, ban any player
* Admin can delete account of every player
* Admin can join any game
* Admin can delete any game
* Admin can see the log of the whole site
* Admin can use administration tools

</details>

***

### US15 - As a user, I would like to have a chat in order to be able to communicate with the other players / members of the site.

* US15.1 - As a user, I would like to have a chat in the home page to be able to find random players and play with them.

<details>
<summary>Details</summary>
<br>
## Description :<br>
In order to find playmates, I would like to have a messaging service on the home page accessible to all members, with modern communication tools (like emojis)
<br><br>
## Critère de validation: <br>
      This user story will be validated when a user can read ,write and send message, and if possible, send emojis.
***
</details>

* US15.2 - As a user, I would like to be able to speak in a chat in games in order to discuss with the participants, and to have social interactions
<details>
<summary>Details</summary>
<br>
## Description :<br>
In order to be able to have a social dimension, I would like to be able to discuss with my friends, or with the other players present on the table, in order to be able to laugh, discuss ...
<br><br>
## Critère de validation: <br>
      This user story will be validated when a user can read, write and send messages in the game chat.
***
</details>

***


### US16 - As a user, I want to be able to see my score throughout the game
<details>
<summary>Détails</summary>
<br>
## Description :<br>
A user will be able to check the score throughout the game in order to compare with the opponents
<br><br>
## Critère de validation: <br>
      This user story will be validated when a user will be able to see his score throughout the game
</details>

***


### US18 - As a user, I want to be able to delete my own account and the datas

<details>
<summary>Détails</summary>
<br>
## Description :<br>
A User will have the choice to click on a button in the Profile page, in order to delete his accout If he clicks on this button, his account and these data will be instantly deleted <br><br>
## Critère de validation: <br>
    This user story will be validated when a user will be able to click on a button to delete his account
</details>


***


### US19 - As a user, I want to be able to choose if he want to share cookies, or not.

<details>
<summary>Détails</summary>
<br>
## Description :<br>
A banner will be display on the bottom of the page, while the custommer don't accept the cookies, the banner will stay there on the whole site. The custommer have the choice to accept or not the cookies <br><br>
## Critère de validation: <br>
    This user story will be validated when a banner will prevent the custommers than our website is using cookies
</details>

***
## US20 - As a user, I want to play with different rules for President so I can change the way I play [Gabrielle]

-Description:<br>
Adding game-changing rules to President will provide a new and fresh way to play with the cards in your hand.


<details>
<summary> US20.1 - Eight Stop </summary>
### US20.1 - As a user, I want to stop the round using the 8 card to give myself an advantage.

-Description: <br>
This game modifier makes the eight cards more powerful in a game of President. When a player plays any number of 8s, the turn cycle immediately ends. When that happens, that player can start a new sequence.
<br><br>
-Validation:<br>
This user story will be validated when the user can end the round whenever they play an Eight card.
</details>

<details>
<summary> US20.2 - Revolution </summary>
### US20.2 -  As a user, I want to play a set (four cards) of the same value to reverse the game's card strength.

-Description: <br>
When a player plays all four cards of the same value (a set), card strength reverses! That means that 3 is now the strongest card and 2 is the weakest card. This effect lasts until the end of the round or someone also plays a set during a round.
<br><br>
-Validation: <br>
This user story will be validated when the user can end the round and reverse card strength whenever they play a set.

</details>