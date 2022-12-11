# Introduction 

## Purpose 

This document provides a comprehensive architectural overview of the system, using a number of different architectural views to depict different aspects of the system. It is intended to capture and convey the significant architectural decisions which have been made on the system. 

## Scope 

This document describes the technical architecture of the LogicGame project, including the classes and use cases. 

## Definitions, Acronyms, and Abbreviations 

| Abbrevation | Description                       |
|-------------|-----------------------------------|
| API         | Application programming interface |
| SRS       |	Software requirements specification |
| UC	|Use case |
| VCS|	Version control system |
|n/a	|not applicable |
| tbd |	to be determined|



## References 

| Title                         | link                                     |
|-------------------------------|------------------------------------------|
| SRS                           | [Software-Requirements-Specification](https://github.com/i3ene/decksterous/wiki/Software-Requirements-Specification) |
| UCS draw level selector              | https://github.com/tim-far/LogicGame/blob/master/Documentation/UCS%20draw%20level%20selector.md |
| UCS draw level		| https://github.com/tim-far/LogicGame/blob/master/Documentation/UCS%20draw%20level.md	|
| UCS load level		| https://github.com/tim-far/LogicGame/blob/master/Documentation/UCS%20load%20level.md  |
| mock up play level            | https://github.com/tim-far/LogicGame/blob/master/Documentation/mock%20up%20play%20level.jpg |
| mock up select level          | https://github.com/tim-far/LogicGame/blob/master/Documentation/mock%20up%20select%20level.jpg |
| mock up draw level            | https://github.com/tim-far/LogicGame/blob/master/Documentation/mock%20up%20play%20level.jpg	|

## Overview 

This document contains the goals and constraints as well as the logical, deployment and implementation.

# Architectural Representation  

Angular and Nodejs communicate between each other with the help of the HTTP Client. Together they represent the controller of our architecture. The resulting templates of Angular create our view and MariaDB as our database maintains our models.

## MVC
![MVC](https://i3ene.github.io/decksterous/diagrams/architecture.drawio.svg)

## Class Diagrams

### Database Models
![Models](https://i3ene.github.io/decksterous/diagrams/database_models.drawio.svg)

### Frontend
Since Angular is fully oriented about its import/export framework, the entry point of everything is `app.module`. Therefor everything needs to export to or import from `AppModule`. The diagrams are done by hand, since tools to generate these diagrams do not really exist for an Angular environment and/or break.\
Components and Features that are not yet implented are displayed as simple objects with no attributes or methods.

#### App
![App](https://i3ene.github.io/decksterous/diagrams/app_class_diagram.drawio.svg)

#### Services
![Services](https://i3ene.github.io/decksterous/diagrams/services_class_diagram.drawio.svg)

#### Models
![Models](https://i3ene.github.io/decksterous/diagrams/models_class_diagram.drawio.svg)

### Backend
Since we are working with `Express.js` our structure centralizes on the `Routes`. There `Controllers`, `Middleware` and `Database Models` come together. Our models are defined in our [Architecture](https://github.com/i3ene/decksterous/wiki/Architecture) with the structure of our MVC.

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

# Architectural Goals and Constraints  

The final goal for this game project would be having multiple levels that can be selected and played. We want to have an overview where you can select the level.   
Every level is supposed to be different. The higher the level the more difficult it should be. 

# Use-Case View  

1[](Use%20Case.png)

## Use-Case Realizations 

n/a

 
# Logical View  

## Overview 

![](component%20architecture.png)



## Architecturally Significant Design Packages 

![](Class%20Diagram.PNG)

# Deployment View  

tbd

# Implementation View
 n/a

# Design Patterns

Since we are a unity project our design patterns are a little bit more complicated and special.  
We are explaining everything on our blog:
[https://logicgame775066249.wordpress.com/2020/05/22/design-patterns/](https://logicgame775066249.wordpress.com/2020/05/22/design-patterns/)

# Metrics

Since we are a unity project our metrics are a little bit more complicated and special.  
We are explaining everything on our blog:
[https://logicgame775066249.wordpress.com/2020/05/29/metrics/](https://logicgame775066249.wordpress.com/2020/05/29/metrics/)