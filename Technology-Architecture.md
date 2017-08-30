# Technology of **Banana**

**Banana** requires a Web crawler, a Internet bot which recolect information about game prices in different sites periodically. In adition, there are moments, like offer periods (Cyber Day for example), when many people search prices for buy online. For these reasons, and stay operative as long as possible, it needs a robust architecture.

## Technology Architecture Diagram

Here is the approved Diagram 😄

![Architecture](https://drive.google.com/file/d/0B2Y7zxLENeBzMXVRaE4zd0gyMmc/view?usp=sharing)

## Technology specifications

Banana use the following technologies:

### Front-end

* ReactJS

### Back-end

* API
* * Ruby on Rails
* * Unicorn
* Scraping
* * Nokogiri
* * Mechanize
* WebServer
* * Nginx
* Queue
* * Sidekiq
* * Redis

### DBMS

* PostgreSQL
* MongoDB