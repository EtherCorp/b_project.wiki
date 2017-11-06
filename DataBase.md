# Database for banana
## SQL Database
  This database was designed for all the static data from the game page,in which they can observe the specific data that will be stored in it.

![Database schema](https://scontent.fscl7-1.fna.fbcdn.net/v/t1.0-9/22814162_10214365357071794_3765196265793853112_n.jpg?oh=6550bb5b76878fbbcb15865bbb17b3c7&oe=5A70EA4A)

## Dictionary of the sql
- Entity: **users**
This entity aims to store all the data of the user of our web page.
* First_name: corresponds to the real names of a user
* Last_name: corresponds to the surnames of a user
***
- Entity: **wishlist**
This entity is an intermediary between games and users. It serves to relate all the games you want to track their prices variations for later purchase or consultation.
***
- Entity: **games** 
Entity that stores the basic game info as a non-physical title and abstracting itself from external definitions.
***
- Entity: **products** 
A product is an item that contains one or more games in itself and can be found in diferent stores, e.g. from a single title to a game collection, all of them launched for the same console (or platform).
***
- Entity: **game_asociations** 
Entity that contains the games x product asociations and, also, the relation of each existing asociation to their respective platform and involved companies. 
***
- Entity: **genres**
Entity that is responsible for storing the categories or genres of a game. Ex: Action, Survival, 2D, Indie, Terror, etc.
***
- Entity: **developers**
Entity that indicates the specific developers of a game
***
- Entity: **store**
Entity that is in charge of storing the necessary data of a store, like the url of its homepage.
***
7.Entity: **game_prices**
Intermediary entity that serves, to keep track of price variations, according to it's date, in addition to indicating if it has discounts on that date of a particular game.
***
8.Entity: **classification**
Entity thas is in charge of storing the age classification standard of games
***
