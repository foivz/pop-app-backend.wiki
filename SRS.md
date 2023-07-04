# System Requirements Specification for POP-App Backend application

This project's aim is to write a new backend for the POP-App project.

## 1. Introduction
### 1.1 Purpose
This document serves to specify system requirements for software that's meant to track one's finances. Requirements specification is based on an already existing, obsolete PHP application. Such specification clearifies the functionality of the future application, making it easier to establish Issues and set up TDD for the new project.
This specification will serve original developers as well as any future developers, possibly even students who would maintain it in the future.

The structure of the document is based on the _IEEE 830-1998 Recommended Practice for Software Requirements Specifications_ document, although it is written with some modifications.

### 1.2 Scope
New software product is going to be named "POP-App Backend".

This software will provide an HTTP RESTful web service based on JSON body messages and JWT tokens for managing the infrastructure of a trading application. It is going to access the database using the ORM, get the required data and return it. It is not going to provide the HTML/JS/CSS of a web application.

The original PHP application was extremely poorly written in 2019. Previous application failed to implement proper RESTful standard, failed to use standard Gitflow, crashed regulary, was based on simple PHP scripts and parsing POST arrays - even used PHP statements! This application aims to remedy all of these errors. Furthermore, it aims to be easily extendable, something previous application was completely opposite of.

#### 1.2.1 Problem domain
This chapter covers the problem domain.

Application is based on interaction between users.

Each user exists in a yearly event. Every piece of data that the users come in touch with is related to exactly one event - the currently set active event.
In order to login after registering, a user must be approved by admin.

User can have a role of admin or a normal user. Normal user either be an buyer or a seller at a given moment. It would be safe to say such a system has somewhat of a state-machine attributes - depending on a state (buyer/seller), backend responds differently at user's API requests.

A a seller, user offers **products** and **packages of products** (discounted for quantity). As a buyer, user can buy products from other sellers. Transaction is made when a seller generates an invoice and the buyer finalizes it. Finalization of an invoice takes the amount from the seller and the money from the buyer, triggering a web socket message to the seller.

User who registers as a seller opens a store and is considered the store's owner. Every buyer must belong to a store which they pick during registration. When a buyer switches to a seller role for their own store, they can only access the store's balance. All users in a store share this same store's "wallet" and each store starts with no money. It makes money by selling. Buyers are initialized with 0 funds, but are set funds via web app - funds which they can spend on items. User in a seller state can not buy - seller can only sell products to other buyers.

A user can be registered without a role and a store. However, in that case, they cannot log in until their role/store is set.

### 1.3 Defnitions, acronyms, and abbreviations
**PHP** - _interpreted, weakly typed programming language_

**TDD** - _Test-Driven Development_

**RESTful services** - Architectural style of web services

**ORM** - Object-relational mapping

### 1.4 References

Frontend application: https://github.com/foivz/pop-app-flutter

### 1.5

The rest of the document states functional requirements for the application. It firstly describes the future software product in general, states its features, lists detailed descriptions of functional requirements, and lastly lists non-functional requirements.

## 2 Overall description
Application such as this one provides a well standardized and well documented API. Behind every API lies a larger infrastructure of data storage and business logic. This chapter describes the application in more detail with these factors in focus.

### 2.1 Product perspective
This product is not totally self-contained. Its purpose is to serve as a backend to an already existing Flutter application and a future Angular web application for managing students.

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
| _Login User_                           |       Login a user in the application / get valid JWT.          | POST `/api/v2/users/login` |
| _Register User_                        |       Register a user by using user's main defining attributes  | POST `/api/v2/users` |
| _Set Role_                             |       Dynamically change role. It is already explained in 1.2.1 that changing role works similiar to changing a state of a state machine. API behaves differently for a buyer and a seller. | PATCH `/api/v2/users/{userId}/role` |
| _Assign a Role to a User_              |       Assigns a starting role to a user. If a user is a seller, also sets the new store with chosen name and makes the user a store owner. If user is assigned a buyer role, an existing store name needs to be passed.      | POST `/api/v2/users/{userId}/role` |
| - | - | - |
| _Create a Store_                       |       **SELLER ONLY**: Create a store.                                                        | POST `/api/v2/stores` |
| _Get All Stores_                       |       **BUYER ONLY**: Get all stores to be selected by a newly registered buyer.              | GET `/api/v2/stores` |
| _Get One Store_                        |       Get a store using its id.                                                               | GET `/api/v2/stores/{storeId}` |
| _Get One Store's Id By Name_           |       Get a store id using its name. This endpoint serves only to optimize the app.           | GET `/api/v2/stores/{storeName}` |
| _Assign a Store_                       |       Assign a store to a user.                                                               | POST `/api/v2/users/{userId}/store` |
| - | - | - |
| _Get Products_                         |       If user is a seller - get a list of products belonging to a seller. If user is a buyer - get a list of products that a buyer has access to (all available except those in their own store)      | GET `/api/v2/users/{userId}/products` |
| _Add New Product_                      |       **SELLER ONLY**: Add new product. If no sent image, default image is going to be used.     | POST `/api/v2/stores/{storeId}/product` |
| _Edit Product_                         |       **SELLER ONLY**: Edit product information without editting its image.                      | PUT `/api/v2/stores/{storeId}/product/{productId}` |
| _Upload New Product's image_           |       **SELLER ONLY**: Upload new product image                                                  | POST `/api/v2/stores/{storeId}/product/{productId}/image` |
| _Delete Product_                       |       **SELLER ONLY**: Delete a product by id                                                    | DELETE `/api/v2/stores/{storeId}/product/{productId}` |
| - | - | - |
| _Add New Package_                      |       **SELLER ONLY**: Add a package of products. If no sent image, default image is going to be used.               | POST `/api/v2/stores/{storeId}/package` |
| _Edit Package_                         |       **SELLER ONLY**: Update package information without editting its image.                                        | PUT `/api/v2/stores/{storeId}/package/{packageId}` |
| _Upload New Package's image_           |       **SELLER ONLY**: Upload new package image.                                                                     | POST `/api/v2/stores/{storeId}/package/{packageId}/image` |
| _Add To Package_                       |       **SELLER ONLY**: Add products to a package. It's multiple products packed together, with a discount.           | POST `/api/v2/stores/{storeId}/package/{packageId}/image` |
| _Delete Package_                       |       **SELLER ONLY**: Delete a package                                                                              | DELETE `/api/v2/stores/{storeId}/package/{packageId}` |
| _Get All Packages_                     |       Seller gets their own store's packages. Buyer gets all available packages except those from their own store.   | GET `/api/v2/users/{userId}/package` |
| _Get One Package_                      |       Get a package by its id.                                                                                       | GET `/api/v2/users/{userId}/package/{packageId}` |
| - | - | - |
| _Get Wallet Balance_                   |       Get current balance state of the user. If user is buyer, then remaining funds for buying. If user is seller, then earned funds from selling.           | GET `/api/v2/users/{userId}/balance` |
| _Set Wallet Balance_                   |       **ADMIN ONLY**: Set balance state of the buyer user. If user is seller, the funds they use as a buyer get updated.                                     | POST `/api/v2/users/{userId}/balance` |
| _Get All Invoices_                     |       Get all invoices, both finalized and unfinalized (with status clearly emphasized).                                                                     | GET `/api/v2/users/{userId}/invoices` |
| _Get Invoice_                          |       Gets an invoices by its id.                                                                                                                            | GET `/api/v2/users/{userId}/invoices/{invoiceId}` |
| _Generate Invoice_                     |       **SELLER ONLY**: Creates an invoice to be used for selling. This is done when seller verbally agrees with user to sell a product and selects products/packages to be sold. This generation results in QR/NFC/Textual code used to finalize the invoice.                                                    | POST `/api/v2/stores/{storeId}/invoices` |
| _Finalize Invoice_                     |       **BUYER ONLY**: Finalize invoice by its code (not UUID!). Disabled for invoices generated inside user's own store! Triggers an automatic web socket message for seller to be notified of the transaction's outcome (successful/unsuccessful).                                                              | PATCH `/api/v2/invoices/{invoiceId}` |
| _Cancel Invoice_                       |       **SELLER ONLY**: Delete an invoice if seller quits the selling process before finalization. Finalized invoice gets canceled - funds return to buyer and product's quantities reset for seller. Still doesn't delete an invoce, only marks it as canceled. It's impossible to delete a finalized invoice!   | DELETE `/api/v2/stores/{storeId}/invoices/{invoiceId}` |

### 2.2 Product functions


### 2.3 User characteristics

### 2.4 Constraints

### 2.5 Assumptions and dependencies

## 3 Specific requirements

### 3.1 Functional requirements

### 3.2 Non-Functional requirements