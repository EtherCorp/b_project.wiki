# Banana Project - Sprint 4 Report

**Date: October 12th, 2017**

## User functionality
* **Associated PR**: #3 and #6
* **Implemented functionality:**
Allows to interact with users via API.
* **Technical details:**
Usage of the following gems, devise, omniauth, devise_token_auth, dotenv-rails.
Table user created.
* **Usage:**
Must the done through interacting with the API (Postman can be used to test functionalities)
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