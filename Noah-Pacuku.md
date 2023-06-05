Attached are the following:
Use case scenarios
Client


S_U1 Client is not logged in
1.	Client can see all products available for sale
2.	Client can see all products out of stock at the moment (if they’re still up on the site)
3.	Client can access the helper AI 
4.	Client can start the registration process or sign in to an  existing account
5.	Client can see the technician services offered but cannot make appointments
6.	Client can see a timeline of previous giveaways/events but cannot become part of the upcoming ones


S_U2 Client is registering 
1.	Client clicks on the “registration” button
2.	Client provides the requested information (name, contact information, payment options)
3.	Client adds a password
4.	Client clicks “Complete”


S_U3 Client is signing in
1.	Client clicks on the “sign in” button
2.	Client enters their username and password
3.	If they do not recall their password they click the “forgot my password” button and receive a new temporary password in their email
4.	Client clicks the “Ok” button 


S_U4 Client is signed in
1.	Client can see all products available 
2.	Client can see all products currently out of stock 
3.	Client can request personalization’s
4.	Client can request appointments with technicians
5.	Client can enter giveaways
6.	Client can try to join events
7.	Clients can talk to customer service
8.	Client can leave reviews on products or staff

S_U5 Client adding to cart
1.	Client chooses the products they like
2.	Client clicks the “add to cart” button
3.	Client is shown items other clients have often bought along with said product



S_U6 Client checking out
1.	Client finishes adding products to cart
2.	Client clicks the “Your Cart” button
3.	Client rechecks if they want to buy all the products in the cart
4.	Client is asked to confirm their postal address
5.	Client is presented a window with the total amount to be paid and is asked if they wish to proceed with making the payment with the card linked on their account
6.	If the payment is confirmed the client will be informed on the date the items are expected to arrive, otherwise they’re asked to provide another payment method. If no such method is provided the client will be returned to their “Your Cart” menu


Requirements 27-40 on Chapter 3

* Client UC

![signedinclient](https://user-images.githubusercontent.com/102754957/233747620-65ee31ba-9f3b-4397-88c9-a5a016e9e63e.png)

* General UC 

![C6B5B244-CAF7-4AAC-967D-9525606676AB](https://user-images.githubusercontent.com/102754957/233747358-39af3305-536d-4464-a8fa-22a07b82557a.jpg)


* Registering Activity Diagram

![Sign Up](https://user-images.githubusercontent.com/102754957/232118391-76736f6a-6c32-4a64-bfe5-6ddcd98ec29c.png)

* Signing in Activity Diagram

![Client Signed in](https://user-images.githubusercontent.com/102754957/232118532-4ff05294-248b-4fbd-b648-15c44adcc009.png)

* Ordering State Diagram

![stated](https://user-images.githubusercontent.com/102754957/232723870-842ec843-438d-41d4-952a-b1bcc0bd1fe7.jpg)

* Personalization State Diagram

![personalization (1)](https://user-images.githubusercontent.com/102754957/232724136-1db6bcd8-a8e3-4a83-b6f3-12cbd4f180a1.jpg)

Use Case explanations 1.1-1.12

* Client logged in Class Diagram
![general-signed in (1)](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/d3f7401e-1ae5-49f5-ab12-c315ffded0b4)


* Client making order and payment Class Diagram
![general-payment and delivery](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/6f9632c8-5d0e-4d79-8a9c-157ba618f9a6)

* Event Class Diagram
![general-event](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/ea442bb2-f236-4613-9cf2-47d63f2df011)

* Giveaway Class Diagram
![general-giveaway](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/2555636f-a645-4b18-adbf-1dd6f17d9054)


* General Class Diagram
![general-general](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/70497741-56f9-4b1c-baa8-d08ffd22596e)


* Order and Payment Sequence Diagram
![order and payment sequence (1)](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/12459cd1-32b3-48de-8591-943355a3ea71)

* Shopkeeper modifying items Sequence Diagram
![Shopkeeper modifyaddchange sequencediagram](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/c38b2343-ee57-48dd-84c3-fd768340adf8)



* Admin modifying items Sequence Diagram
![Admin modifyaddchange sequencediagram](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/d0a7ed10-b150-4ddd-b050-49d6b40126b2)



* Sign in Communication Diagram
![login collab diagram (2)](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/5f9e7291-d24b-48e2-b88d-e1022a0fb2bd)



* Order and Payment Communication Diagram
![order payment final collab](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/598bdc86-89ee-46bc-9bda-5e7eb2c86364)


* User Interface Requirements 
* Domain Requirements 

* Relational Schema
![relational schema](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/e36580e7-7edb-4943-9260-ce2dc40f8dff)

* DFD Level 0
![DFD-level 0](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/7eddee4f-f1d4-465c-b6af-6ff7423959e3)

* DFD Level 1
![DFD-level 1](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/f3ae622d-c3ae-45c7-bbfe-60894656cad1)

Design Patterns
* Signed in Client Homepage
![clientsignedinvisual](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/5b6bd684-2e3e-4d51-8647-e1aa175afbe0)

* Signed in Client Events
![Events Client Orpheurs](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/ae1109b4-9685-44b0-bf18-32df7d78f321)

* Signed in Client Giveaways
![Giveaaway Client Orpheurs](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/5dcb55d4-b3db-4533-9df2-ba103a8469e6)

* State Pattern
![state pattern](https://github.com/noahpacuku/SM-D_Group_14/assets/102754957/29988b02-6b59-4a27-8a9b-20a1e9cc9222)
