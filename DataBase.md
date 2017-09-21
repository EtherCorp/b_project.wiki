# Database for banana
## SQL Database
  This database was designed for all the static data from the game page,in which they can observe the specific data that will be stored in it.

![Database schema](https://media.discordapp.net/attachments/335245504541884437/360530630347456568/SQL_BANANA.png?width=824&height=468)

## Dictionary of the sql
1.Entity: Users
***
This entity aims to store all the data of the user of our web page.
***
Explanation of attributes
* First_name: correspond to the real names of a user
* Last_name: correspond to the surnames of a user
***
2.Entity: Wishlist
***
This entity is an intermediary between games and users. It serves to relate all the games you want to track their prices variations for later purchase or consultation.
***
Explanation of attributes
* Date: corresponds to the date a user added a game to their wishlist
***
3.Entity: Games 
***
Entity central to the others, which contains the main data of a game and are unique.
***
4.Entity: Category
***
Entity that is responsible for storing the categories or genres of a game. Ex: Action, Survival, 2D, Indie, Terror, etc.
***
5.Entity: Developers
***
Entity that indicates the specific developers of a game
***
6.Entity: Developers
***
Entity that indicates the specific developers of a game
***
7.Entity: Store
***
Entity that is in charge of storing the necessary data of a store, like the url of its homepage.
***
8.Entity: Log_history_game
***
Intermediary entity that serves, to keep track of price variations, according to its date, in addition to indicating if it has discounts on that date of a particular game.
***
9.Entity: Classification
***
Entity thas is in charge of storing the age classification standard of games
***
## No SQL 
 This database was designed for all the dynamic data, wich is:
* Language
* Number of players
* Comments
* Description of games

