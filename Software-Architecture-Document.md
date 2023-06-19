## Table of contents

- [1. Introduction](#1-introduction)
  * [1.1 Purpose](#11-purpose)
  * [1.2 Scope](#12-scope)
  * [1.3 Definitions, Acronyms, and Abbreviations](#13-definitions--acronyms--and-abbreviations)
  * [1.4 References](#14-references)
  * [1.5 Overview](#15-overview)
- [2. Architectural Representation](#2-architectural-representation)
- [3. Architectural Goals and Constraints](#3-architectural-goals-and-constraints)
    + [MVVM](#mvvm)
    + [Frontend](#frontend)
    + [Backend](#backend)
- [4. Use-Case View](#4-use-case-view)
  * [4.1 Use-Case Realizations](#41-use-case-realizations)
- [5. Logical View](#5-logical-view)
  * [5.1 Overview](#51-overview)
  * [MVC](#mvc)
  * [Authentication](#authentication)
    + [How do we use Authentication?](#how-do-we-use-authentication-)
      - [Frontend](#frontend-1)
      - [Backend](#backend-1)
  * [5.3 Architecturally Significant Design Packages](#53-architecturally-significant-design-packages)
- [6. Process View](#6-process-view)
  * [6.1 Testing](#61-testing)
    + [6.1.1 Environments](#611-environments)
- [7. Deployment View](#7-deployment-view)
- [8. Implementation View](#8-implementation-view)
  * [8.1 Overview](#81-overview)
  * [8.2 Layers](#82-layers)
  * [8.3 Class Diagrams](#83-class-diagrams)
    + [Database Models](#database-models)
    + [Frontend](#frontend-2)
      - [App](#app)
      - [Services](#services)
      - [Models](#models)
    + [Backend](#backend-2)
      - [Server](#server)
      - [Routes](#routes)
      - [Controllers](#controllers)
      - [Middleware](#middleware)
      - [Utils](#utils)
      - [Game](#game)
- [9. Data View](#9-data-view)
- [10. Design Patterns](#10-design-patterns)
- [11. Quality/Metrics](#11-quality-metrics)

# 1. Introduction 

## 1.1 Purpose 

This document provides an overview of our software architecture. With several architectural views, it depicts different aspects of the system. It is intended to capture and convey the significant architectural decisions which have been made for the system.

## 1.2 Scope 

This document describes the technical architecture of the `Decksterous` project, including the classes and use cases. 

## 1.3 Definitions, Acronyms, and Abbreviations 

| Abbrevation | Description                       |
|-------------|-----------------------------------|
| API	| Application programming interface |
| SRS	| Software requirements specification |
| UC	| Use case |
| VCS	| Version control system |
| SPA	| Single Page Application |
| BDD	| Behaviour Driven Development |
| n/a	| not applicable |
| tbd	| to be determined |



## 1.4 References 

| Title                         | Link                                     |
|-------------------------------|------------------------------------------|
| Blog                          | [Decksterous Blog](https://blog.decksterous.digital/) |
| SRS                           | [Software Requirements Specification](https://github.com/i3ene/decksterous/wiki/Software-Requirements-Specification) |
| UC Create new Decks           | [Create new Decks](https://github.com/i3ene/decksterous/wiki/UC:-Create-new-Decks) |
| UC Trade Items		| [Trade Items](https://github.com/i3ene/decksterous/wiki/UC:-Trade-Items) |
| UC Invite Friend              | [Invite Friend](https://github.com/i3ene/decksterous/wiki/UC:-Invite-Friend) |
| UC Show Rankings              | [Show Rankings](https://github.com/i3ene/decksterous/wiki/UC:-Show-Rankings) | 
| UC Buy Shop Items             | [Buy Shop Items](https://github.com/i3ene/decksterous/wiki/UC:-Buy-Shop-Items) |



## 1.5 Overview 

This document contains the goals and constraints as well as the logical, deployment, implementation and data views of our application.

# 2. Architectural Representation  

The general architectural structure for Decksterous can be split into a frontend and backend. The frontend implements the user interface and the interaction with the backend functionalities. The backend instance will provide all client data needed. Additionally, the backend contains the complex game logic for handling player interaction to restrain "cheating". The following UML diagram gives a simple architectural overview over everything:

![View](https://i3ene.github.io/decksterous/diagrams/view_frontend_backend.drawio.svg)

The frontend internally follows the MVVM pattern, which can be depicted as following.
This pattern connects the View and the Model via two-way data bindings. Actual DOM manipulations and output formatting are abstracted away into Directives and Filters
This pattern separates the View components again into a functional part (the ViewModel) and a purely representational part (View) while the model remains analogous to the back end.

![MVVM](https://i3ene.github.io/decksterous/diagrams/mvvm_angular.drawio.svg)

The backend itself doesn't use a framework like that, we created an appropriate structure which is realized via TypeScript Classes and ES Models via these models we let them work with each other.

Angular and Nodejs communicate with each other with the help of the HTTP Client. Together they represent the controller of our architecture. The resulting templates of Angular create our view and MariaDB as our database maintains our models.

# 3. Architectural Goals and Constraints  

### MVVM

As mentioned in chapter two, frontend and backend are using the MVVM pattern. This is the way how a SPA is normally set up.

### Frontend

The desktop application is written in TypeScript (superset of JavaScript). Angular is structured for SPAs and therfore retrieves data from the backend.

- Model: Classes modelled after/by backend classes
- View: Activities
- ViewModel: Specific functionalities and network operations

### Backend

The backend is also written with TypeScript. This contains all the core functionalities for our game logic and manages our models. It delivers data to the frontend applications to be displayed.

# 4. Use-Case View  

![Diagram](https://i3ene.github.io/decksterous/diagrams/use_case_diagram.drawio.svg)

## 4.1 Use-Case Realizations 

n/a
 
# 5. Logical View  

## 5.1 Overview

Our controller is built out of Angular and Node.js. The HttpClient makes communication between the frontend (Angular) and the backend (Node.js) possible.

## MVC

![MVC](https://i3ene.github.io/decksterous/diagrams/architecture.drawio.svg)

## Authentication

### How do we use Authentication?
To identify the user we generate a "JSON Web Token (JWT)" on login and add this to every request HEAD with `x-access-token`.

#### Frontend
Login request body payload:
```json
{
   "name": "MyName"
   "password": "MyPassword"
}
```
Login sequence:
```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Database
    Client->>+API: Login Request
    API->>+Database: Get User
    Database-->>-API: User Result
    API->>API: Check Password
    API-->>-Client: Send JWT
    Client->>Client: Store Token
```

#### Backend
Any backend process with authentication needed:
```mermaid
sequenceDiagram
    participant Client
    participant API
    Client->>+API: Any Request
    API->>API: Verify Token
    API->>API: Retrieve User Information
    API->>API: Process Request
    API-->>-Client: Any Response
```

## 5.3 Architecturally Significant Design Packages

Currently, we do not have a proper diagram which showcases both system class diagrams together because we could find a way to generate a class diagram out of the Angular components. You can view the seperated implementation in [8.3 Class Diagrams](#83-class-diagrams).

# 6. Process View

## 6.1 Testing
We use BDD and therefore "Gherkin" files for defining and running our tests. You can read up on some test scenarios in our [Use Cases](#14-references).

### 6.1.1 Environments
- [Cucumber](https://cucumber.io/) "Behaviour Driven Development (BDD)" tool
- [Protractor](https://www.protractortest.org/#/) "end-to-end (e2e)" test framework
- [protractor-cucumber-framework](https://www.npmjs.com/package/protractor-cucumber-framework) for angular - [Guide](https://codeburst.io/bdd-with-angular-and-cucumberjs-8cb4c33c2dff)
- [Chai](https://www.chaijs.com/api/assert/) assertion tests

---

> "A common mistake that people make when trying to design \
> &ensp;something completely foolproof is to underestimate the ingenuity \
> &ensp;of complete fools." \
> \
> ~ Douglas Adams, 'Mostly Harmless'

# 7. Deployment View

Currently, there are no deployments. We are still developing the technologies and logic needed to fully interact with all functionalities. Until the first working prototype there are no deployments planned.

# 8. Implementation View

## 8.1 Overview

n/a

## 8.2 Layers

n/a

## 8.3 Class Diagrams

### Database Models
![Models](https://i3ene.github.io/decksterous/diagrams/database_models.drawio.svg)

### Frontend
Since Angular is fully oriented about its import/export framework, the entry point of everything is `app.module`. Therefore everything needs to export to or import from `AppModule`. The diagrams are done by hand since tools to generate these diagrams do not really exist for an Angular environment and/or break.\
Components and Features that are not yet implemented are displayed as simple objects with no attributes or methods.

#### App
![App](https://i3ene.github.io/decksterous/diagrams/app_class_diagram.drawio.svg)

#### Services
![Services](https://i3ene.github.io/decksterous/diagrams/services_class_diagram.drawio.svg)

#### Models
![Models](https://i3ene.github.io/decksterous/diagrams/models_class_diagram.drawio.svg)

### Backend
Since we are working with `Express.js` our structure centralizes on the `Routes`, where `Controllers`, `Middleware` and `Database Models` come together.

#### Server
![Server](https://i3ene.github.io/decksterous/diagrams/api_class_diagram.drawio.svg)

#### Routes
![Routes](https://i3ene.github.io/decksterous/diagrams/routes_class_diagram.drawio.svg)

#### Controllers
![Controllers](https://i3ene.github.io/decksterous/diagrams/controllers_class_diagram.drawio.svg)

#### Middleware
![Middleware](https://i3ene.github.io/decksterous/diagrams/middleware_class_diagram.drawio.svg)

#### Utils
![Utils](https://i3ene.github.io/decksterous/diagrams/utils_class_diagram.drawio.svg)


#### Game
![Game](https://i3ene.github.io/decksterous/diagrams/game_class_diagram.drawio.svg)

# 9. Data View

n/a

# 10. Design Patterns

n/a

# 11. Quality/Metrics

n/a