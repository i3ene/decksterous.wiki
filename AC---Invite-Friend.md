# 1 Invite Friend
Trading operation

## 1.1 Brief Description
Every user has the option to trade items from their friend list. A connection between two players is required for this action.

- cards and friends needed
- description: trade items
- location: inside the friend list, there will be a 'trade' button
- time: whenever two users are willing to trade some of their items 


# 2 Flow of Events
## 2.1 Basic Flow
- User clicks on the 'friend list' button
- User clicks on the 'trade items' button next to a friend
- User sees their friends and can select one of them
- The friend receives a 'trade'-request they can accept or decline
- Friend accepts the request
- Users can select items out of their inventory and see the selections displayed in real-time.
- Both users click on the 'accept trade' button
- User has acquired items now in their inventory

### 2.1.1 Activity Diagram

![Diagram](https://i3ene.github.io/decksterous/diagrams/activity_invite_friend.drawio.svg)

### 2.1.2 Mock-up

![Mockup](https://i3ene.github.io/decksterous/diagrams/mockup_trade_items.svg)

### 2.1.3 Narrative
```gherkin
Feature: trade items

  As a signed-in user
  I want to trade items with my friends

  Background:
    And I am on the homepage

  Scenario: select a friend for trading
    Given I am signed in with username "USER" and password "PASSWORD"
    And I am on the "main" page
    When I press the "friend list" button
    Then I am on the "friend list" page
    When I press the "trade items" button
    Then I am on the "trade items" page
    When I select a friend listed on this page
    Then they will receive a 'trade'-request
  
Scenario: friend refuses the request
    Given the friend is refusing the request
    Then I will receive a pop-up
    Where I get informed that the request was declined


Scenario: friend accepts request
    Given the friend is accepting the request
    Both players will see the trade menu
    Where I can select the cards I want to trade
    And I see the cards my friend selects


Scenario: either player aborts the trade action
    Given either player clicks on the 'cancel trade' button
    Then both users receive a pop-up which says 'Trade cancelled'

Scenario: both players click on the 'accept trade' button
    Given both players click on the 'accept trade' button
    Then I will receive a pop-up which says 'Trade successfully'
    And I can find my new items in the inventory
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
