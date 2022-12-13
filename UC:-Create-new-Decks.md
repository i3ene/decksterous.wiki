# 1 Create Decks


## 1.1 Brief Description
Every user can create new decks with the already-owned cards. It is possible to create different card decks for each game mode.


- required resources (must have, optional) ??
- the place/location -> in the inventory
- the date and time the operation takes place -> whenever the user decides to 


# 2 Flow of Events
## 2.1 Basic Flow
- The user clicks on the "inventory" button
- The user fills in and selects "create new deck"
- Cards can be selected and added to the deck
- There will be a "create deck" button to add the recently created deck to the user's decks.
- The user clicks on "cancel" to close the form without saving the deck.

### 2.1.1 Activity Diagram

![Diagram](https://i3ene.github.io/decksterous/diagrams/activity_create_decks.drawio.svg)

### 2.1.2 Mock-up

![Mockup](https://i3ene.github.io/decksterous/diagrams/mockup_inventory.svg)

![Mockup](https://i3ene.github.io/decksterous/diagrams/mockup_create_deck.svg)


### 2.1.3 Narrative
```gherkin
Feature: Create new decks

  As a signed-in user
  I want to create a new deck
  to play with.

  Background:
    I am on the homepage

  Scenario: open the inventory page
    Given I am signed in with username "USER" and password "PASSWORD"
    And I am on the "main" page
    When I press the "inventory" button
    Then I am on the "inventory" page

  Scenario: enter valid data and save the operation
    Given I am signed in with username "USER" and password "PASSWORD"
    And I am on the "inventory" page
    When I select "create new deck"
    Then I enter a "deck name"
    When I press "select cards"
    Then I add cards to the deck
    And I press the "save" button
    Then the deck is saved inside the inventory
    And I receive a "success" message

Scenario: enter invalid deck name
   Given I am signed in with username "USER" and password "PASSWORD"
   And I am on the "inventory" page
   When I select "create new deck"
   And I enter a deck name
   Then I receive an error 
   And I can enter a different deck name

 
```

## 2.2 Alternative Flows
(n/a)

# 3 Special Requirements
(n/a)

# 4 Preconditions
## 4.1 Login
The user has to be logged in to the system.

# 5 Postconditions
(n/a)
 
# 6 Extension Points
(n/a)