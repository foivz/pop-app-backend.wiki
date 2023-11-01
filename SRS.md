# System Requirements Specification for POP-App Back-end application

This project's aim is to write a new back-end for the POP-App project.

## 1. Introduction
### 1.1 Purpose
This document serves to specify system requirements for software that's meant to track one's finances. Requirements specification is based on an already existing, obsolete PHP application. Such specification clarifies the functionality of the future application, making it easier to establish Issues and set up TDD for the new project.
This specification will serve original developers as well as any future developers, possibly even students who would maintain it in the future.

The structure of the document is based on the _IEEE 830-1998 Recommended Practice for Software Requirements Specifications_ document, although it is written with some modifications.

### 1.2 Scope
New software product is going to be named "POP-App Back-end".

This software will provide an HTTP RESTful web service based on JSON body messages and JWT tokens for managing the infrastructure of a trading application. It is going to access the database using the ORM, get the required data and return it. It is not going to provide the HTML/JS/CSS of a web application.

The original PHP application was extremely poorly written in 2019. Previous application failed to implement proper RESTful standard, failed to use standard Gitflow, crashed regularly, was based on simple PHP scripts and parsing POST arrays - even used PHP statements! This application aims to remedy all of these errors. Furthermore, it aims to be easily extendable, something previous application was completely opposite of.

#### 1.2.1 Problem domain
This chapter covers the problem domain.

Application is based on interaction between users.

Each user exists in a yearly event. Every piece of data that the users come in touch with is related to exactly one event - the currently set active event.

In order to login after registering, a user must be approved by admin.
User can have a role of admin or a normal user. Normal user either be an buyer or a seller at a given moment. It would be safe to say such a system has somewhat of a state-machine attributes - depending on a state (buyer/seller), back-end responds differently at user's API requests. Admins do not belong to stores, but can buy, so they can be imagined as buyers without stores.

A a seller, user offers **products** and **packages of products** (discounted for quantity). As a buyer, user can buy products from other sellers. Transaction is made when a seller generates an invoice and the buyer finalizes it. Finalization of an invoice takes the amount from the seller and the money from the buyer, triggering a web socket message to the seller.

User who registers as a seller opens a store and is considered the store's owner. Every buyer must belong to a store which they pick during registration. When a buyer switches to a seller role for their own store, they can only access the store's balance. All users in a store share this same store's "wallet" and each store starts with no money. It makes money by selling. Buyers are initialized with 0 funds, but are set funds via web app - funds which they can spend on items. User in a seller state can not buy - seller can only sell products to other buyers.

A user can be registered without a store. However, in that case, they cannot log in until 
- _seller_ - they create a store
- _buyer_ - their store is assigned to them.

### 1.3 Definitions, acronyms, and abbreviations
**PHP** - _interpreted, weakly typed programming language_

**TDD** - _Test-Driven Development_

**RESTful services** - Architectural style of web services

**ORM** - Object-relational mapping

### 1.4 References

Front-end application: https://github.com/foivz/pop-app-flutter

### 1.5

The rest of the document states functional requirements for the application. It firstly describes the future software product in general, states its features, lists detailed descriptions of functional requirements, and lastly lists non-functional requirements.

## 2 Overall description
Application such as this one provides a well standardized and well documented API. Behind every API lies a larger infrastructure of data storage and business logic. This chapter describes the application in more detail with these factors in focus.

### 2.1 Product perspective
This product is not totally self-contained. Its purpose is to serve as a back-end to an already existing Flutter application and a future Angular web application for managing students.

#### 2.1.1 Dependencies
It uses a database. In project's initial phase, it's going to be an H2 database, but later a transition is going to be made to MySQL hosted on the same server.

As a Spring Boot project, it uses the following dependencies:
* _H2 Database_
* _Spring Boot Devtools_
* _Spring Web_
* _Spring Security_
* _MySQL Driver_
* _Spring REST Docs_

#### 2.1.2 Endpoints
The software should enable the following interfaces at its initial release.

_These endpoints are used in the front-end application._

_The web application uses endpoint that are going to be later defined as issues (outside of this SRS)._

| Name | Purpose | Endpoint |
| ---- | ------- | -------- |
| _Login User_                           |       Login a user in the application / get valid JWT.          | POST `/api/v2/auth/login` |
| _Register User_                        |       Register a user by using user's main defining attributes  | POST `/api/v2/auth/register` |
| _Refresh Token_                        |       When user's token expires, user can use a provided refresh token to generate a new token pair | POST `/api/v2/auth/refresh-token` |
| _Activate/Deactivate User_             |       **ADMIN ONLY**: Activate a registered user to accept them and thereby enable them to log in. Deactivate a user to deny their account from logging in. | PATCH `/api/v2/users/{userId}/activated` |
| _Set Role_                             |       Dynamically change role. It is already explained in 1.2.1 that changing role works similar to changing a state of a state machine. API behaves differently for a buyer and a seller. | PATCH `/api/v2/users/{userId}/role` |
| _Assign a Store_                       |       Assign employee to store.   | PATCH `/api/v2/users/{userId}/store` |
| - | - | - |
| _Get Wallet Balance_                   |       Get current balance state of the user. If user is buyer, then remaining funds for buying. If user is seller, then store's funds earned from selling.           | GET `/api/v2/balance` |
| _Set Wallet Balance_                   |       **ADMIN ONLY**: Set balance state of the buyer user. If user is seller, the funds they use as a buyer get updated.                                     | PATCH `/api/v2/users/{userId}/balance` |
| - | - | - |
| _Create an event_                     |       **ADMIN ONLY**: Create a new event under which all users, stores, products and packages exist at a time. | POST `/api/v2/events` |
| _Activate an event_                     |       **ADMIN ONLY**: Activate an event. Switches entire application context to another event. | PATCH `/api/v2/events/active` |
| - | - | - |
| _Create a Store_                       |       **SELLER ONLY**: Create a store.                                                        | POST `/api/v2/stores` |
| _Get All Stores_                       |       **BUYER ONLY**: Get all stores to be selected by a newly registered buyer.              | GET `/api/v2/stores` |
| _Get One Store_                        |       Get a store using its id.                                                               | GET `/api/v2/stores/{storeId}` |
| _Get One Store's Id By Name_           |       Get a store id using its name. This endpoint serves only to optimize the app.           | GET `/api/v2/stores/{storeName}` |
| - | - | - |
| _Get Products_                         |       If user is a seller - get a list of products belonging to a seller. If user is a buyer - get a list of products that a buyer has access to (all available except those in their own store)      | GET `/api/v2/products` |
| _Add New Product_                      |       **SELLER ONLY**: Add new product. If no sent image, default image is going to be used.     | POST `/api/v2/products` |
| _Edit Product_                         |       **SELLER ONLY**: Edit product information without editing its image.                      | PUT `/api/v2/product/{productId}` |
| _Upload New Product's image_           |       **SELLER ONLY**: Upload new product image                                                  | POST `/api/v2/product/{productId}/image` |
| _Delete Product_                       |       **SELLER ONLY**: Delete a product by id                                                    | DELETE `/api/v2/product/{productId}` |
| - | - | - |
| _Get One Package_                      |       Get a package by its id.                                                                                      | GET `/api/v2/package/{packageId}` |
| _Get All Packages_                     |       Seller gets their own store's packages. Buyer gets all available packages except those from their own store. Admin gets all packages related to the current event.  | GET `/api/v2/packages` |
| _Get All Products from a Package_      |       Gets all products wrapped in a package.  | GET `/api/v2/packages/{packageId}/products` |
| _Add New Package_                      |       **SELLER ONLY**: Add a package of products. If no sent image, default image is going to be used.               | POST `/api/v2/packages` |
| _Edit Package_                         |       **SELLER ONLY**: Update package information without editing its image.                                        | PUT `/api/v2/packages/{packageId}` |
| _Upload New Package's image_           |       **SELLER ONLY**: Upload new package image.                                                                     | POST `/api/v2/packages/{packageId}/image` |
| _Add To Package_                       |       **SELLER ONLY**: Add products to a package. It's multiple products packed together, with a discount.           | POST `/api/v2/packages/{packageId}/products` |
| _Delete Package_                       |       **SELLER ONLY**: Delete a package                                                                              | DELETE `/api/v2/packages/{packageId}` |
| - | - | - |
| _Get All Invoices_                     |       Get all invoices available to the user, both finalized and unfinalized (with status clearly emphasized). Admin gets all the invoices generated during current event. | GET `/api/v2/invoices` |
| _Get Invoice_                          |       Gets an invoices by its id.                                                                                                                            | GET `/api/v2/invoices/{invoiceId}` |
| _Generate Invoice_                     |       **SELLER ONLY**: Creates an invoice to be used for selling. This is done when seller verbally agrees with user to sell a product and selects products/packages to be sold. This generation results in QR/NFC/Textual code used to finalize the invoice.                                                    | POST `/api/v2/invoices` |
| _Finalize Invoice_                     |       **BUYER ONLY**: Finalize invoice by its code (not ID!). Disabled for invoices generated inside user's own store! Triggers an automatic web socket message for seller to be notified of the transaction's outcome (successful/unsuccessful).                                                              | PATCH `/api/v2/invoices/{invoiceId}` |
| _Cancel Invoice_                       |       **SELLER ONLY**: Delete an invoice if seller quits the selling process before finalization. Finalized invoice gets canceled - funds return to buyer and product's quantities reset for seller. Still doesn't delete an invoce, only marks it as canceled. It's impossible to delete a finalized invoice!   | DELETE `/api/v2/invoices/{invoiceId}` |

**Important:** All store-related endpoints (CRUD on products, packages, invoices) need to check whether the user belongs to the store he provided in the request JSON body!

### 2.2 Product functions

POP-App backend application consists of two sets of features: obligatory and additional.

Obligatory features make for the core of the new application. Additional features are optional to implement after the obligatory ones are finished.

#### 2.2.1 Obligatory features

POP-App Backend provides an API for complete managing of a users-per-store-based marketplace. Such requirement includes:
1. Registering - User can register a new account.
2. Logging in - User can login and receive a secure JWT identifying token.
17. Activating a user - Admin can activate a newly registered user right before they are able to access the application.
16. Setting buyer's balance - Admin can set other buyer's wallet balance to be spent on buying.
18. Creating a new event - Admin can create a new event.
3. Changing role - User can choose between being a seller and a buyer at any given time.
4. Creating a store - User can create a store which they will use to sell products and in which other store employees are going to be added.
5. Selecting a store - User can select a store they belong to.
6. Adding a product to a store - Seller can add a product with an optional image to their store.
7. Editing a product - Seller can edit any added product.
8. Removing a product from a store - Seller can remove products no longer being sold.
9. Putting products inside a package with a discount - Seller can set a discount for a set of products.
10. Editing a package without changing the products inside of it - Seller can rename a package.
11. Removing a package - Seller can remove a package when it's no longer valid as a pack of products.
12. Selling a product and/or a package - Seller can create an invoice for any number of products and/or packages on stock.
13. Finalizing an invoice - Buyer can commit a transaction by finalizing an invoice created by a seller.
14. Getting user's balance - Buyer can fetch remaining funds to buy with, seller can see store's earned funds.
15. Getting all invoices - User can receive invoices that are related to them as buyers or to their store as sellers.

#### 2.2.2 Additional features
1. Editing user info - User can change their information.
2. Getting all available products - Buyer can receive a list of available products other than those from their own store.
3. Getting other users' profiles - User can look at other user's profile, their balance, their store.
4. Getting other stores' information - User can receive some other store and its rank on the leader-boards to compare it with their own.
5. Chatting with other users - User can find any other user and chat with them.
6. Introduce web socket messages for any events - Events such as new product, new package, new user in store, new store, all trigger a web socket message just like the invoice creation does.

### 2.3 User characteristics
Users of this back-end solution are programmers who are going to use the provided RESTful API on the POP-App front-end application.
Users of the mobile front-end application are students of 3rd year of _Economy of entrepreneurship_ studies.
Users of the web front-end application are teachers who set money for students in their buyer roles and monitor store's successes.

Programmers who are going to be using the provided API are well-versed in RESTful architectural style and have access to this software's documentation.
Both front-end user groups have good technological knowledge and now how to use their respective platforms. Teachers are taught on how to use the admin privileges.

### 2.4 Constraints
There are no constraints, but the application must absolutely NOT ever return a 500 code. Also, application needs to be available 100% of the time during the event's duration. Using Spring Boot hosted on a Tomcat server should take care of that.
Since the expected users are students and teachers of limited technical knowledge, some of them might use their actual AAI LDAP user credentials. It is absolutely necessary to prevent any harm to this data by encrypting the passwords using SHA 256 and 32 byte salt as soon as password is first sent to the server or a user updates a password.

Admin's session should exist only for a time-restricted period.

### 2.5 Assumptions and dependencies
This application depends on having a valid back-end set up with working MySQL database. Port 80 needs to be port-forwarded to the application for application to receive user HTTP requests.
The business rules of the application must not change. That includes: the role count, role changing, permissions of store's employees, product and package types.

## 3 Specific requirements

The following requirements should be externally perceivable by users, operators, or other external systems. They are organized to maximize readability. This chapter was written with regards to _INCOSE Guide to Writing Requirements V3.1_.

### 3.1 Functional requirements

#### FR-1

| Identifier | FR-1 |
| ---------- | ---- |
| Claim | System shall enable registration to any person with access to the front-end application. |
| Explanation | Registering enables user to access all of the service's endpoints. Registration is done using the following attributes: first name, last name, username, email, password, role. Username valid only if more than 4 characters. Password is valid only if with more than 7 characters and with at least one number. In order to complete the registration, a user also needs to provide their role which can either be "buyer" or "seller". *Admin role CANNOT be selected nor set by using the implementation behind this requirement!* Later, a store needs to be selected (either by selecting a store as a buyer or by creating a new one as a seller, see FR-4 and FR-5 for reference).

Error handling on FR-1:
- If a user tries to submit an invalid username, an error code is sent: `101: ERR_USERNAME_INVALID`.
- If a user tries to submit a username that's already in use, an error code is sent: `102: ERR_USERNAME_USED`.
- If a user tries to submit an email that's in an invalid format, an error code is sent: `103: ERR_EMAIL_INVALID`.
- If a user tries to submit an email that's already in use, an error code is sent: `104: ERR_EMAIL_USED`.
- If a user tries to submit an invalid password, an error code is sent: `105: ERR_PASSWORD_INVALID`.
- If a user tries to register with a role that is not valid: `106: ERR_ROLE_INVALID`.
- If a user tries to submit an invalid first name, an error code is sent: `107: ERR_FIRSTNAME_INVALID`.
- If a user tries to submit an invalid last name, an error code is sent: `108: ERR_LASTNAME_INVALID`.


***

#### FR-2

| Identifier | FR-2 |
| ---------- | ---- |
| Claim | System shall enable changing of _activated_ status of the registered user to users logged in as the Admin role. |
| Explanation | After registration, every user must first wait until the user with a Admin role accepts/activates them. Activating is done when a user with role Admin submits a registered user's username as a parameter for activation. Activated/Accepted user can log in afterwards. Acceptance can also be taken away when a user is _deactivated_ so that a user can no longer log in. It's switchable by any admin.

Error handling on FR-2:
- If an Admin tries to activate or deactivate a user that doesn't exist: `201: ERR_USER_INVALID`.
- If an Admin tries to activate a user that was already activated: `202: ERR_ALREADY_ACTIVATED`.
- If an Admin tries to deactivate a user that was already deactivated: `203: ERR_ALREADY_DEACTIVATED`.


***

#### FR-3

| Identifier | FR-3 |
| ---------- | ---- |
| Claim | System shall enable logging in to the registered user activated by the admin. |
| Explanation | Logging in requires a valid username or password and provides a token pair: a JWT that's valid for 60 seconds and a refresh token that's valid for 1 day. JWT payload contains the user's ID. Response from logging in includes the following data: user's id, first name, last name, username, email, current role as a string (either `buyer`, `seller` or `admin`), balance. If logged in user is not an admin, the response also contains store's id and the store's name. **It is very important to note:** normal/non-admin user can **only** log in to event in which they have been registered! When user's JWT token expires, user can access a route for refreshing tokens and refresh a token pair.

Error handling on FR-3:
- If a user with provided username does not exist: `301: ERR_USER_INVALID`.
- If the user's passwords do not match up: `302: ERR_PASSWORD_INVALID`.

Warnings on FR-3:
- If the user has not chosen their store yet: `304: WARN_STORE_NOT_SET`


***

#### FR-4

| Identifier | FR-4 |
| ---------- | ---- |
| Claim | System shall enable creating stores to the sellers. |
| Explanation | A normal (non-Admin) user can create a store after registration and before activation/acceptance. After choosing the role `seller`, the user can apply a store name which, if not taken, becomes a new store given to that user. Each store is defined by its ID and a unique name. Of course, store also contains the event it belongs to and its current funds. Store is related to its employees and products/packages. User must be in the `seller` role to create a store, or they can be an admin.

Error handling on FR-4:
- If a seller tries to register a store's name with less than 4 characters: `401: ERR_STORE_NAME_INVALID`.
- If a seller tries to create a store, but is already assigned to one: `402: ERR_SELLER_ALREADY_HAS_STORE`
- If user cannot create store with current role: `403: ERR_ROLE_NOT_APPLICABLE`.

***

#### FR-5

| Identifier | FR-5 |
| ---------- | ---- |
| Claim | System shall enable store assignment to the user that is registered. |
| Explanation | A normal (non-Admin) user can be assigned a store after registration and activation. When assigned a store, the user chooses between being a seller in that store or a buyer when interacting with another store's employees. User must be in the `buyer` role to be assigned a store.

Error handling on FR-5:
- If a buyer tries to join a non-existent store: `501: ERR_STORE_NOT_AVAILABLE`.
- If a buyer tries to join a store, but is already assigned to one: `502: ERR_BUYER_ALREADY_HAS_STORE`.

***

#### FR-6

| Identifier | FR-6 |
| ---------- | ---- |
| Claim | System shall enable creating events to users with the Admin role. |
| Explanation | Admin can create a new event. New event is defined by its name and date created. There is also an `is_active` attribute in the database, but it is false by default. An event encompasses users from one year with their respective products, packages and stores. All users except admins are tied to only one event. When a user registers, they are connected to currently active event.

Error handling on FR-6:
- If the name of the new event has less than 5 characters: `601: ERR_EVENT_NAME_IS_INVALID`.
- If the name of the new event is already in use: `602: ERR_EVENT_NAME_IN_USE`.

***

#### FR-7

| Identifier | FR-7 |
| ---------- | ---- |
| Claim | System shall enable activating events to users with the Admin role. |
| Explanation | Admin can activate an event by using its ID number. Only one event can be active at a time. All users except admins are tied to only one event, which means that users can log in only when their event is active. When a user registers, they are connected to currently active event. Same goes for create operations for stores, products and packages. Only admins are not related to any event and operate across all events.

Error handling on FR-7:
- If the event with given ID does not exist: `701: ERR_EVENT_NON_EXISTENT`.
- If the event is already active: `702: ERR_EVENT_ALREADY_ACTIVE`.

***

#### FR-8

| Identifier | FR-8 |
| ---------- | ---- |
| Claim | System shall enable users with the Admin role to set a buyer's balance. |
| Explanation | Every buyer needs a starting balance to start buying. Admin gets to choose how high to set a balance to each individual user or to bulk of users. Balance is an integer, but the two last digits represent cents. Note that funds are not euros, but figurative "POP" currency. However, that detail shouldn't be emphasized anywhere but the front-end. This requirement requires admin to be able to set funds to a single user as well as a list of users at the same time, to the same currency. When balance is set to the `seller` user, the amount **does not** go to user's store - rather, it goes into the user's personal funds for when the user switches to `buyer` role.

Error handling on FR-8:
- If balance is over 9999.99 POP (balance > 999999): `801: ERR_AMOUNT_TOO_LARGE`.
- If balance is less than 0: `802: ERR_AMOUNT_NEGATIVE`

***

#### FR-9

| Identifier | FR-9 |
| ---------- | ---- |
| Claim | System shall enable changing of the roles to registered and activated users. |
| Explanation | Every normal/non-admin user must be able to change their role at any moment from `buyer` to `seller` and vice versa. Changing roles has great impact on functionality of the application for a user. This functional requirement itself, however, changes nothing but an attribute in the user's data. Changing of roles changes the way products/packages and balance are fetched, and also denies access to some routes (e.g. user cannot create product when in `buyer` role, but can when in `seller` role). User can request a role change even before acceptance. Admin cannot change roles since they act as buyers without stores with extended permissions.

Error handling on FR-9:
- If invalid role is requested: `901: ERR_ROLE_NOT_AVAILABLE`.
- If user is Admin: `902: ERR_CANNOT_CHANGE_ADMIN_ROLE`.

***

#### FR-10

| Identifier | FR-10 |
| ---------- | ---- |
| Claim | System shall enable users to add products to their assigned store when in `seller` role. |
| Explanation | Products are items being sold. Each product belongs to a single store. Only the store's employees (activated users with assigned stores and with role `seller`) can add new products to their store. Product is defined by name, description, price and quantity on storage. A product can be added with or without an image. Product name is invalid if its name consists of zero letters (e.g. only emojis or whitespaces), or of over 50 characters. Product description is invalid if less than 10 characters or if it consists of zero letters (e.g. only numbers or emojis). Price is invalid if contains letters or is equal or less than zero. Quantity cannot contain characters or be negative. If product is added without an image, a default image is used. [Default image is defined in the Appended resources](https://github.com/foivz/pop-app-backend/wiki/Appended-resources#default-product-image) part of the documentation. (It features a camera on a red background with a single-stroke crossed sign atop of it.) Default image is in the "img" folder of the root of the application. That folder contains all product images sorted in folders named after the event ids. Uploaded image cannot have less than 10 KB in size. Image cannot have more than 200 KB in size. If the uploaded image exceeds that size, it is resized automatically to come as close as possible to that size, +-50KB. It is stored with the filename in following string format: `./img/{0}/img_{1}_{2}_{3}_{4}.png`, _where 0=eventId, 1=productId, 2=productStore, 3=uploaderId, 4=datetime in format "14:37:15_13-07-2023"_. Default image is stored in the database as `null`, but retrieved as a route to the default image: `./img/default_product_image.png`.

Error handling on FR-10:
- If user adds a product with the name already used by their or by another store: `1001: ERR_NAME_IN_USE`.
- If user adds a product with an invalid name: `1002: ERR_NAME_INVALID`.
- If user adds a product with an invalid description: `1003: ERR_DESCRIPTION_INVALID`.
- If user adds a product with an invalid price: `1004: ERR_PRICE_INVALID`.
- If user adds a product with an invalid quantity: `1005: ERR_QUANTITY_INVALID`.

Warnings on FR-10:
- If user adds a product without an image: `1006: WARN_DEFAULT_IMAGE_SET`.

***

#### FR-11

| Identifier | FR-11 |
| ---------- | ---- |
| Claim | System shall enable users to edit products in their assigned stores when in `seller` or `admin` role. |
| Explanation | Any added product in a store can be edited. A `seller` can edit textual information: product's name, description, price or amount in stock. The `seller` can also re-upload the image. Same rules apply to product's attributes as defined in FR-10. Admins can also edit products.

Error handling on FR-11:
- If user edits the product with the name already used by their or by another store: `1101: ERR_NAME_IN_USE`.
- If user edits the product with an invalid name: `1102: ERR_NAME_INVALID`.
- If user edits the product with an invalid description: `1103: ERR_DESCRIPTION_INVALID`.
- If user edits the product with an invalid price: `1104: ERR_PRICE_INVALID`.
- If user edits the product with an invalid quantity: `1105: ERR_QUANTITY_INVALID`.
- If product doesn't exist: `1106: ERR_PRODUCT_NON_EXISTENT`.
- If product belongs to other store: `1107: ERR_NOT_OWNER`.
- If user is not in a seller (or admin) role: `1108: ERR_NOT_SELLER`.

***

#### FR-12

| Identifier | FR-12 |
| ---------- | ---- |
| Claim | System shall enable . |
| Explanation | .

Error handling on FR-12:
- If (...): `1201: ERR_`.

***

#### FR-13

| Identifier | FR-13 |
| ---------- | ---- |
| Claim | System shall enable . |
| Explanation | .

Error handling on FR-13:
- If (...): `1301: ERR_`.

***

#### FR-14

| Identifier | FR-14 |
| ---------- | ---- |
| Claim | System shall enable . |
| Explanation | .

Error handling on FR-14:
- If (...): `1401: ERR_`.

***

#### FR-15

| Identifier | FR-15 |
| ---------- | ---- |
| Claim | System shall enable . |
| Explanation | .

Error handling on FR-15:
- If (...): `1501: ERR_`.

***

#### FR-16

| Identifier | FR-16 |
| ---------- | ---- |
| Claim | System shall enable . |
| Explanation | .

Error handling on FR-16:
- If (...): `1601: ERR_`.

***

### 3.2 Non-Functional requirements

#### 3.2.1 Communication

All communication from and to this API is in the JSON message format.

All errors have an error code and a prefix:
- ERR = Error. Request failed.
Other message prefixes can be:
- WARN = Warning. Request succeeded, but action required.
- INFO = Information. Request succeeded, but pay attention.

All request messages except the login and register ones provide a JWT as `Authorization` key in the request header with format: `Bearer {token}`

##### 3.2.1.1 Error handling for various errors

If the JWT has expired: `1: ERR_JWT_EXPIRED`.

If the JWT is not valid: `2: ERR_JWT_INVALID`.

If the request body is not valid: `3: ERR_BAD_BODY` (primarily meant for bad requests).

If the refresh token is expired: `5: ERR_REFRESH_TOKEN_EXPIRED`.

If the refresh token is invalid: `6: ERR_REFRESH_TOKEN_INVALID`

If role is not applicable for current action: `7: ERR_ROLE_NOT_APPLICABLE`

If role is not applicable for current action: `8: ERR_NOT_ACTIVATED`

If user does not have permission to execute wanted action: `9: ERR_AUTHORIZATION_NOT_SUFFICIENT`

##### 3.2.1.2 API Response specification
All response messages received from this service have the following format:
- success: boolean
- message: string

_{if success == false}_
- error_code: int
- error_message: string

_{if success == true}_
- data: []

#### 3.2.2 Changing the user's role
_Doesn't include Admin users._
A normal user can change a role at any given moment. Changing the user's role also affects the way other APIs work.
When the user's role changes, his balance is fetched differently, products are fetched differently... All of this is described in more detail in [2.1.2 Endpoints](https://github.com/foivz/pop-app-backend/wiki/SRS#212-endpoints).