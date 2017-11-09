# Banana Project - Sprint 6 Report

**Date: November 8th, 2017**

## Models Refactor

### Done:
* Updated DB diagram.
* Refactored all models from solution's DB Diagrama (last version).
* Mapped all models relations.

### To do:
* Test for model classes.

### Use example:
On Rails Console (Rails c):
* Create
```
> game = Game.new
```
* Set atributes
```
> game.name = 'StarCraft'
> game.description = 'A futuristic RTS game'
```

* Persist
```
> game.save
```
* ActiveRecord 'create' method can be used too
```
> game = Game.create(name: 'Starcraft', description: 'A futuristic RTS game')
```

## Scraping modularized and persisted in mongo using Sidekiq and Redis
* **Associated Pull Request:** #16
* **Implemented functionality:**
Scrapes Zmart, Sniper and Weplay's websites queued in Sidekiq. subsequently, it is stored in a Mongo Database
* **Technical details:**
Use of the gems **Redis, Sidekiq and Mongo**
The information obtained in the scraping process is sended to a queue.the elements in this queue are manage with workers that store them in MongoDB.
* **Usage:**  
Start rail's webserver.  
  
      Rails s  
* Start Redis server  

      redis-server  
* Start Mongo Service   

      mongod  
* Start Sidekiq  

      bundle exec sidekiq  

* Start the rails console

      rails console
  

In the browser, copy the follwing URL for monitoring the queue:

    http://localhost:3000/sidekiq

This Pull Request only allows to obtain the information, and saved in a NoSQL database.

* **For the next Sprint:**
In the upcoming sprint it is expected to be able save the information obtained in the relational database.

# Read games from igdb API
**Associated Pull Request:** #17

### Implemented functionality
Read games from IGDB API, with developer, publishers, keywords, genres, platforms, alternative_names. Also, added a task for execute it and test funtionality.

### Technical details

* Use of gems ** Faraday and Faraday Middleware**
* Info obtained from api of igdb.
* Needs a database table, igdb_keys.
* Balance keys if is necessary.

### Usage  

* Install new gems
```
bundle install
```
* Create db (if necessary) and migrate
```
rake db:create
rake db:migrate
```
* Select some keys from [here](https://docs.google.com/spreadsheets/u/1/d/1_2ZipYeLPA_i9vmLm4wxj5BkuC9UoYL9OTaIJHQcX2w/edit#gid=0) or register [here](https://api.igdb.com/signup). You need execute from `rails c`, for each key
```
key = IgdbKey.create(key: KEY, owner_email: EMAIL, key_class: free)
```
* Execute command and see results
```
rake add_data:games
```

### Next steps
* Store data in a database
* Monitoring system
* Use queues for better queries
* Optimize quantity of API requests 

## Banana's API (in development)
* **Associated Pull Request:** #18
* **Implemented functionality:**
Single Entity Crud funcionalities (get, post and update), JSON defined as data format.
* **Technical details:**
Implementation of the gem Grape and Grape Entity for the construction of the API.
* **Usage:**  
* Install gems
```
bundle install
```
* Create and migrate the DB if required
```
rake db:create
rake db:migrate
```
* Install POSTMAN as browser extension (Chrome/Firefox)
* Run the app
```
bundle exec rails s
```
* Type in the search bar the route of a resource such as 'games' through Postman and test the functionalities.
I.E: 'games' resource
```
http://localhost:3000/api/v1/games
```
Then:
 
![1](https://user-images.githubusercontent.com/22105546/32583032-57496936-c4d0-11e7-92c7-0b09b2114cfe.png)

And for the POST method: 

![02](https://user-images.githubusercontent.com/22105546/32583116-aa503fb0-c4d0-11e7-91e0-64808f7b1246.png)

Obtaining:
![03](https://user-images.githubusercontent.com/22105546/32583153-e048bc0a-c4d0-11e7-96df-7d41a1f91099.png)


* **For the next Sprint:**
Get all remaining functions done (web page requests and populate functions).

# General: things to do in the next sprint

* Create Front-end
* Create Monitoring module
* Integrate the different modules
* Connect Front-end and Back-end