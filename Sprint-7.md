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

## Monitoring Module
* **Associated Pull Request:** #24
* **Implemented functionality:**
Monitor Server hardware status and Monitor Stores status to register if they're online.

### Server Monitoring:
* Disk usage (GB and %)
* CPU usage (%)
* Active memory used (RAM)
* Bandwidth (Rx and Tx)
* Disk I/O (writes and reads)
This is logged in the application’s Database

### Store Monitoring:
* Check Net status via ping with online pages.
* Google
* Facebook
* Twitter

*This pages are always online, so we can use them to check our net status*

Check Stores status and log on Database.

### Usage
First, all gems must be installed
```
bundle install
```
Rake task can be executed to test this feature
* Server monitoring
```
bundle exec rake monitor:usage
```
* Net status and store monitoring (actually monitoring Zmart status)
```
bundle exec rake monitor:ping
```
## Home Page
* **Associated Pull Request:** #
* **Implemented functionality:**
Initial homepage (with fake data) connected to the application technologies.

* **Technical details:**
Technologies: 
* React js.
* Materialize.
* Webpacker
* Foreman gem.

* **Usage:**  
First, all gems must be installed
```
bundle install
```
Install webpacker
```
rails webpacker:install
rails webpacker:install:react
```
Install foreman
```
gem install foreman
```
Then starts foreman  
```
foreman start
```