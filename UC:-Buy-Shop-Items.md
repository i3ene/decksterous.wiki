# 1 Buying items from the marketplace

## 1.1 Brief Description
Every user has the option to buy items from the shop.

- players, items, enough currency needed
- description: buy items from the marketplace
- location: button in the side navigation bar
- time: whenever a user wants to buy an item


# 2 Flow of Events
## 2.1 Basic Flow
- User clicks on the 'Marketplace' button
- User can see the items offered on the marketplace
- User can buy the items if they have enough in-game currency

### 2.1.1 Activity Diagram

![Diagram](https://i3ene.github.io/decksterous/diagrams/activity_buy_item.drawio.svg)

### 2.1.2 Mock-up

![Mockup](https://i3ene.github.io/decksterous/diagrams/mockup_marketplace.png)

### 2.1.3 Narrative
```gherkin
Feature: buy items

  As a signed-in user
  I want to buy an item from the marketplace

  Background:
    And I am on the homepage

  Scenario: show the rankings
    Given I am signed in with username "USER" and password "PASSWORD"
    And I am on the "main" page
    When I press the "marketplace" button
    Then I am on the "marketplace" page
    And I see the offered items
    When I press the button with the shopping cart symbol
    And I have enough in-game currency needed for the specific item
    Then I have the item in my inventory and my in-game currency is lowered


```

## 2.2 Alternative Flows
(n/a)

# 3 Special Requirements
(n/a)

# 4 Preconditions
## 4.1 Login
The user has to be logged in to the system and have in-game currency.

# 5 Postconditions
(n/a)
 
# 6 Extension Points
(n/a)
