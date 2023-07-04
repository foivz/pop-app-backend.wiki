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

User can only have one of the three user roles - buyer, seller and admin. Sellers offer **products** and **packages** of products (at discounted rates) while buyers buy products. Sellers start with no money and make money by selling. Buyers start with predetermined funds which they can spend on items. A seller can not buy - they only sell products to other buyers. A buyer must belong to a store and cannot sell.

A user can be registered without a role and a store. However, in that case they cannot log in until their role/store is set.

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

### 2.1 Product perspective

### 2.2 Product functions

### 2.3 User characteristics

### 2.4 Constraints

### 2.5 Assumptions and dependencies

## 3 Specific requirements

### 3.1 Functional requirements

### 3.2 Non-Functional requirements