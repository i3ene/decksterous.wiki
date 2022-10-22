# Software Requirements Specification

## Table of contents

- [Table of contents](#table-of-contents)
- [Introduction](#1-introduction)
    - [Purpose](#11-purpose)
    - [Scope](#12-scope)
    - [References](#13-references)
- [Overall Description](#2-overall-description)
    - [Vision](#21-vision)
    - [Use Case Diagram](#22-use-case-diagram)
    - [Technology Stack](#23-technology-stack)
- [Specific Requirements](#3-specific-requirements)
    - [Functionality](#31-functionality)
    - [Usability](#32-usability)
    - [Reliability](#33-reliability)
    - [Performance](#34-perfomance)
    - [Supportability](#35-supportability)
    - [Design Constraints](#36-design-constraints)
    - [Purchaseable components](#37-purchased-components)
    - [Interfaces](#38-interfaces)
    - [Applicable Standards](#39-applicable-standards)
- [Supporting Information](#4-supporting-information)

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) describes all specifications for the application "Decksterous". It
includes an overview about this project and its vision, detailed information about the planned features and boundary
conditions of the development process.

### 1.2 Scope

The game is going to be realized as a Webapplication.

Planned Subsystems are:

//TODO

### 1.3 References

| Title                                                     |    Date    | Publishing organization |
|-----------------------------------------------------------|:----------:|-------------------------|
| [Decksterous Blog](https://blog.decksterous.digital/) | 21.10.2022 | Decksterous             |
| [GitHub](https://github.com/i3ene/decksterous)     | 21.10.2022 | Decksterous             |

## 2. Overall Description

The following chapter provides an overview of this project with vision and Overall Use Case Diagram.

### 2.1 Vision

Our idea is to make a battle and collection card game with fully customisable rules. Players will be able to challenge
others and compete against them in different game modes. Before a battle, players can pick their cards for their deck to
play with. Each game can have different rules that are even customisable by players themselves. In certain modes it is
even possible to lose cards permanently, so choose wisely with what cards you want to play! There will also be an option
to upgrade your cards.

### 2.2 Use Case Diagram
<HTML>
<div class="mxgraph" style="max-width:100%;border:1px solid transparent;" data-mxgraph="{&quot;highlight&quot;:&quot;#4C0099&quot;,&quot;nav&quot;:true,&quot;resize&quot;:true,&quot;toolbar&quot;:&quot;zoom layers tags lightbox&quot;,&quot;edit&quot;:&quot;_blank&quot;,&quot;xml&quot;:&quot;&lt;mxfile host=\&quot;app.diagrams.net\&quot; modified=\&quot;2022-10-22T15:18:03.725Z\&quot; agent=\&quot;5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36\&quot; etag=\&quot;yEe7tTjbOxzEH8M9DENV\&quot; version=\&quot;20.5.0\&quot; type=\&quot;github\&quot;&gt;&lt;diagram id=\&quot;XJNOSI2BftMgy4ogSQp6\&quot; name=\&quot;Seite-1\&quot;&gt;5ZrLcpswFIafxst2jMC3ZWznMmmaupPONOlOgWNbE4EcIXzJ01cKwoCEY6dxTOJuPOhISOLX/wmOxg13EC7POZ5Nv7MAaAM1g2XDHTYQ6nhN+asCqyzgpYEJJ0EacvLADXkCHdT3TRISQFxqKBijgszKQZ9FEfiiFMOcs0W52ZjR8qgzPAErcONjakd/k0BM02gXdfL4BZDJNBvZaffSmhBnjfWTxFMcsEUh5J423AFnTKRX4XIAVGmX6ZLed7ahdj0xDpHY5QYE94tk/u3PL37zY9hvd+6e8OiL7mWOaaIfeEbxCrieslhlOsjZz9RlEtITXzDecPtz4IJIpa7wPdARi4kgLJJN7pkQLCw0OKFkoioEm8noVIRUFhx5OWaROMMhococF0DnoNrrCu0FB+nygFE17DCAMU6ofOQ+1v36UgFQM4oFZw9gNxwTSu2oLWCmhpw3LAshLeg5sBAEX8kmWW1mU+1up63Li9wrrg5NCzbJmmHtzsm653wB5YVew1esp2utJ4cJiZU8z6PJ561eX9m3REoW+ospEXAzw76qWUioy2u2B9VQt6yaa4vmNCtU67yXap6lmq1PFJyo7UTZjeI4Jv6z3zAXdrigFmdJFIAauylLUjK+ui0W7lThaysrDpfFyuFKlzZqLsefgNjuBwhKu5y9MgXpWxXKZzEOFAsyL++NVcuhRxgxImec44JaZVxaxorGLOE+6LuKe5nRkecZDjKBSoWxOpJrhVeFZjPVIN59wu2W4bW0w9x5a0l3MmP34vpxdJU0Hy8v6W3r+tfw9GdcsSX7HLAA9RIF/+Gt5FqYVhhrI7ntshwuqiAXVfinuwdyK8VChyJ3ScRtzqos3RVqcmxVoUytgV4lxqntt3miLmq9Zhk21PtHak2akIn/q6kteWcP7NmvT/W6VJ+hOIRayXONHW+9ddaGXuvA6DlF8NYYVqP3thfta5F96cu6+IbebLlPj7bXMjrydkN7X+C2LTMq1WVaiHkQ1wsuMj5VnLrB7RwI3N1h2gpJu05IHNPb7ieFpGctvJ/EMlVXiTZqskWktEoo1AuMZ2SHqCKnPiwwGbEfPD/cC2m9D0WasyfSnAOT5thJnGNZRiIiym4on19FLALj8EqHrIMv86QtJEFAN+FatUu/iVjHNdSuILZd4RpzH90fsHZaGB2v/OZxWv3y22nUMbvfPAOu+MA7rPz2ceYRy4+MzcerW307Lz5i9Z2O8cZu1i2/nQke8dbvudu/lQ8rv51cHrP7jUO5+jcfO8U7YvevtX3haOWg8mdZ6f/hfjNPr9v8yE66jtj8pvq9d1NfFvN/qaQZcv5XH/f0Lw==&lt;/diagram&gt;&lt;/mxfile&gt;&quot;}"></div>
<script type="text/javascript" src="https://viewer.diagrams.net/js/viewer-static.min.js"></script>
</HTML>

//TODO ?

### 2.3 Technology Stack

The technology we use is:

Backend:
-Node.js which will be powered by Express.js for web capability and Socket.io for WebSocket handling

Frontend:
-TypeScript with the Angular and Material frameworks.

IDE:
-IntelliJ and Visual Studio Code

Project Management:
-YouTrack -GitHub -Discord

Deployment:
-not sure yet

## 3. Specific Requirements

This chapter (Requirements Specification) delivers more details about the specific requirements in terms of
functionality, usability and design parameters.

### 3.1 Functionality

This section will explain the different use cases, you could see in the Use Case Diagram, and their functionality.

Until December we plan to implement:

- 3.1.1 Login & Account
- 3.1.2 Picking cards for your deck
- 3.1.3 Challenging other players
- 3.1.4 Competing in tournaments
- 3.1.5 Levelling up
- 3.1.6 Unlocking achievements

#### 3.1.1 Login & Account

Our first milestone is that everyone can login or if they have no account yet, can register. After that we need to make
sure every player has all unlocked cards available to select.

#### 3.1.2 Picking cards for your deck

Since the player has their cards available, they should be able to create different decks with these cards.

#### 3.1.3 Challenging other players

Once the deck is created, there will be an option to challenge other players. It will be a round based 1v1 game, where
each player is able to choose his actions (e.g. play card, attack with already played card, ...)

#### 3.1.4 Competing in tournaments

There is a tournament function planned, where players can get rewards for competing and especially placing good.

#### 3.1.5 Levelling up

The possibility to level up your cards is planned, but we are not sure yet how this will be implemented.

#### 3.1.6 Unlocking achievements

There will be achievements to unlock through playing the game.

### 3.2 Usability

We plan on designing the user interface as intuitive and self-explanatory as possible to make the user feel as
comfortable as possible using the game. Another big point is the fun factor, which should be always given.

#### 3.2.1 Familiar Feeling

We want to implement a webapp with familiar designs and functions. This way users are able to interact in familiar ways
with the application without having to learn new interfaces. The plan is to make everything as easy as possible for the
players.

### 3.3 Reliability

#### 3.3.1 Availability

The server should be available 95% of the time. This also means we have to figure out the "rush hours" of our game
because the downtime of the server is only tolerable when as few as possible players want to play.

#### 3.3.2 Defect Rate

Our goal is that we have no loss of any data. This is important so that the game sessions can carry on, even after one
player disconnects.

### 3.4 Perfomance

#### 3.4.1 Capacity

The system should be able to manage thousands of requests. It should be possible to register as many players as
necessary as well.

#### 3.4.3 App perfomance / Response time

To provide the best perfomance we aim to keep the response time as low as possible, which will make the user experience
much better. This is given because we only put out requests if we really need a component, so nothing gets loaded
unnecessarily.

### 3.5 Supportability

#### 3.5.1 Coding Standards

We are going to write the code by using all of the most common clean code standards. For example we will name our
variables and methods by their functionalities. This will keep the code easy to read by everyone and make further
developement much easier. Our code formatting is going to be handled by 'Prettier', which is a code formatter that
allows all developers to have the same formatting.

#### 3.5.2 Testing Strategy

The application will have a high test coverage and all important functionalities and edge cases should be tested.
Further mistakes in the implementation will be discovered instantly and it will be easy to locate the error.

### 3.6 Design Constraints

We are trying to provide a modern and easy to handle design for the UI as well as for the architecture of our
application. To achieve that the functionalities will be kept as modular as possible.

### 3.7 Purchasable Components

We don't have any purchased components yet. If there will be purchased components in the future we will list them here (
e.g Card packs).

### 3.8 Interfaces

#### 3.8.1 User Interfaces

The User interfaces that will be implented are:

//TODO

### 3.9 Applicable Standards

The development will follow the common clean code standards and naming conventions. Also we will create a definition of
d which will be added here as soon as its complete.

## 4. Supporting Information

The Team Members are:

- Mats Fischer
- Benedikt Müll
- Oliver Saar