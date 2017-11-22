## Refactoring Scraper, Workers and created Driver 
* **Associated Pull Request:** #22
* **Implemented functionality:**
Creation Driver for transformation to unique format and refactoring Scraper modules, Drivers is separated in different file for your modulation.
Refactoring Scraper and separated in different file by page


* **Technical details:**
Use of the gems **Redis, Sidekiq and Mongo**
The information obtained in the scraping process is sended to a queue.the elements in this queue are manage with workers that store them in MongoDB, the next pass is request the data from mongo and trasformation the unique format.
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