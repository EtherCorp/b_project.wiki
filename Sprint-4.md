# Banana Project - Sprint 4 Report

**Date: October 12th, 2017**

## User functionality
* **Associated Pull Requests:** #3 and #6
* **Implemented functionality:**
Allows interaction with users via API.
* **Technical details:**
Use of the gems **devise**, **omniauth**, **devise_token_auth**,
**dotenv-rails**.
Table *users* created.
* **Usage:**
Must the done through interacting with the API (Postman can be used to test
functionalities)
The header must contain the following parameters:

        Accept: application/json
        Content-Type: application/json

Querys can be done, like user creation

    POST mi-ruta:3000/api/auth/

JSON response:

    {
        "email":"esteban.r2@gmail.com",
        "password":"miclave123",
        "password_confirmation":"miclave123",
        "confirm_success_url":"/"
    }

* **For the next Sprint:**
Finish connection with Google through omniauth.
Advance in the connection with Facebook.
Create a roles and authorization system.

## Zmart and Weplay scraping
* **Associated Pull Request:** #2
* **Implemented functionality:**
Scrapes Zmart and Weplay's websites, for the time being, probing both page's
first page of PS4 and XONE games.
* **Technical details:**
Use of the gem **mechanize**
The information obtained in the scraping process is stored in an array. In the 
future, this array must be transformed into a JSON file and stored in MongoDB.
* **Usage:**
Start rail's webserver.

In the browser, copy the follwing URLs:

    http://localhost:3000/zmartPS4 -> Scrapes Zmart's PS4 section
    http://localhost:3000/zmartXBONE -> Scrapes Zmart's XONE section
    http://localhost:3000/weplayPS4 -> Scrapes Weplay's PS4 section
    http://localhost:3000/weplayXBONE -> Scrapes Weplay's XONE section

This method only allows to obtain the information, to show the work in progress.

* **For the next Sprint:**
In the the upcoming sprint it is expecetd to be able to scrape all the pages
of the games in Zmart's and Weplay's websites.

## Monitoring Research
In this case, we found two monitoring gems that would let us know if there are connection problems:
* **God Gem** (simply and goood! :D )
* **Sensu Gem** (more sophisticated :/ )

On the other hand, in terms of simplicity, a function that allows to ping the scrapping sites, would be enough as a basic initial monitoring! and will let us know if the sites are up or down.

To get the ping done automatically, a good way would be to use the "whenever" gem, that allows scheduling the execution of blocks of code at a specific time or by time intervals (awesome right?).
* **For the next Sprint:**
In the the upcoming sprint it is expecetd to be able to implement a initial monitoring module, meaking use of the gem´s established in this research. 
