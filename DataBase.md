# Database for banana
## SQL Database
  This database was designed for all the static data from the game page,in which they can observe the specific data that will be stored in it.

![Database schema](https://scontent-scl1-1.xx.fbcdn.net/v/t1.0-9/22549980_10214361471214650_4161012201069999166_n.jpg?oh=ca578b016e3cb493d3b619bcd7d23e05&oe=5A6CF935)

## Dictionary of the sql
1.Entity: users
***
This entity aims to store all the data of the user of our web page.
***
Explanation of attributes
* First_name: correspond to the real names of a user
* Last_name: correspond to the surnames of a user
***
2.Entity: wishlist
***
This entity is an intermediary between games and users. It serves to relate all the games you want to track their prices variations for later purchase or consultation.
***
Explanation of attributes
* Date: corresponds to the date a user added a game to their wishlist
***
3.Entity: games 
***
Entity central to the others, which contains the main data of a game and are unique.
***
4.Entity: category
***
Entity that is responsible for storing the categories or genres of a game. Ex: Action, Survival, 2D, Indie, Terror, etc.
***
5.Entity: developers
***
Entity that indicates the specific developers of a game
***
6.Entity: store
***
Entity that is in charge of storing the necessary data of a store, like the url of its homepage.
***
7.Entity: game_prices
***
Intermediary entity that serves, to keep track of price variations, according to it's date, in addition to indicating if it has discounts on that date of a particular game.
***
8.Entity: classification
***
Entity thas is in charge of storing the age classification standard of games
***
## No SQL 
This database was designed for all the dynamic data concerning all the items in the eshop (games)


