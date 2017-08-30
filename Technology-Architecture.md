# **Banana's** Technology

**Banana** requires a Web crawler, a Internet bot which recolect information about game prices in different sites periodically. In adition, there are moments, like offer periods (Cyber Day for example), when many people search prices for buy online. For these reasons, and stay operative as long as possible, it needs a robust architecture.

## Technology Architecture Diagram

Here is the approved Diagram 😄

![Architecture](http://i.imgur.com/uHJ2kvL.png)

## Technology specifications

Banana uses the following technologies:

### Front-end

* ReactJS
* API
  * Ruby on Rails
  * Unicorn
* Scraping
  * Nokogiri
  * Mechanize
* WebServer
  * Nginx
* Queue
  * Sidekiq
  * Redis

### DBMS

* PostgreSQL
* MongoDB

## Sequence diagrams

Those are sequence diagrams of important features of Banana:

* Scrapping sequence model

![Scrapping sequence model](http://i.imgur.com/dSF8LbA.png)

* Price request sequence model

![Price request](http://i.imgur.com/dLvF3Cy.png)
