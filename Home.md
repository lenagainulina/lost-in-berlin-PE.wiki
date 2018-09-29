# Lost-in-Berlin Wiki

## Basic description
App offers a quick B2C mediation in a touristic branch. Same model can be later expanded on other service branches. 

### Main feature for the client 
> Click a button, get an offer. 
Enter a basic description of your order (date, time and number of participants), your contact information (phone and/or e-mail) and choose businesses you want to get offers from.  
### Main feature for the business 
> Be the first one to take an order. 
See all orders and their status (active/on hold) in a list. Be the first one to click on active orders to get client’s contact information.

## Basic workflow description 
1. Registration  
* A client doesn’t need to register. 
* A business has a simple registration form: name, last name, brief description, photo.
2. Search
* A client chooses businesses he wants to address in a tinder-like fashion. His location is detected automatically, but he can also change the current location manually.   
3. Order
* As client specifies the date/time and the number of participants (optional fields) and enters his contact information (required field). Then he clicks on a button “post my order”. 
* His order appears in order lists of chosen businesses with the status “active”. 
* Once one of the businesses clicks on the order, it gets client’s contact information and order status changes to “on hold”. 
* Once client and business make a deal, the client clicks the button “close my order”. 
* If a client wants to continue search with the rest of the businesses, he has chosen before, he clicks on “post my order” again. 
* If a client wants to choose other businesses, he starts a new search. 

Order details and contact info of the client are saved on a server.


4. Website: just for the client to search for businesses ans send requests. Also as a commercial for the mobile app.  Businesses use the mobile app to register and to get order notifications.


Order form is passed to the server, where it is saved and filtered by city.

1 part: backend. 
* send orders from the website
* list of guides 
* order form
* notify guides about the order (polling)

## MVP: 
 Send request to the system and save it there.
1. Define API: what we Get and what we Post 
2. Define registration form and get the information about businesses.
3. Define concept of the order form in the db: client's information and list of guides he's chosen for the excursion. 
