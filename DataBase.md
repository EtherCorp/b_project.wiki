# Database for banana
## SQL Database
  This database was designed for all the static data from the game page,in which they can observe the specific data that will be stored in it.

![Database schema](https://scontent-scl1-1.xx.fbcdn.net/v/t1.0-9/23172526_10214456138261267_7918287677769474938_n.jpg?oh=83051676592f31b7c2b58f7928caed05&oe=5A6FF2D1)

## Dictionary of the sql
Entity: **users**
This entity aims to store all the data of the user of our web page.
* First_name: corresponds to the real names of a user
* Last_name: corresponds to the surnames of a user
***
Entity: **wishlist**
This entity is an intermediary between games and users. It serves to relate all the games you want to track their prices variations for later purchase or consultation.
***
Entity: **games** 
Entity that stores the basic game info as a non-physical title and abstracting itself from external definitions.
***
Entity: **products** 
A product is an item that contains one or more games in itself and can be found in diferent stores, e.g. from a single title to a game collection, all of them launched for the same console (or platform).
***
Entity: **game_asociations** 
Entity that contains the games x product asociations and, also, the relation of each existing asociation to their respective platform and involved companies. 
***
Entity: **involved_companies**
This entity consists in all the game_asociations x companies relations, plus the role that they adopted during the development of the respective title for a specific platform.
***
Entity: **genres**
Entity that is responsible for storing the categories or genres of a game. Ex: Action, Survival, 2D, Indie, Terror, etc.
***
Entity: **stores**
Entity that is in charge of storing the necessary data of a store, like the url of its homepage.
***
Entity: **game_prices**
Intermediary entity that serves, to keep track of price variations, according to it's date, in addition to indicating if it has discounts on that date of a particular game.
***
Entity: **normatives** 
This entity stores the basic info of diferent legal age restrictions towards multimedia content available in diferent countries.
***
Entity: **classifications**
Entity thas is in charge of storing the age classification standard of games
***
Entity: **evaluations** 
This entity stores the user's feedback of a store as a number between 1 and 5.
***
Entity: **currencies** 
This entity stores the various money types supported by this web aplication
***