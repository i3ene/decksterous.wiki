# 1 Invite Friend
Inviting friend operation

## 1.1 Brief Description
Every user has the option to send friend invites to other players

- account needed
- description: send a friend invite
- location: inside the profile page dropdown, there will be a search field. There you can search for users and send friend requests.
- time: whenever a user wants to. But in order to have a successful friend request, the other player has to accept it.


# 2 Flow of Events
## 2.1 Basic Flow
- The User clicks on the three dots in the top right corner
- The User sees the friends who are online and a search field below
- The User types in the username of the player they want to add and clicks on 'invite'
- The other player receives a friend request they can accept or decline
- The User accepts the request
- Both users are now friends and have other options available (e.g. trading items)

### 2.1.1 Activity Diagram

![Diagram](https://i3ene.github.io/decksterous/diagrams/activity_invite_friend.drawio.svg)

### 2.1.2 Mock-up

![Mockup](https://i3ene.github.io/decksterous/diagrams/mockup_friend_list.svg)
![Mockup](https://i3ene.github.io/decksterous/diagrams/mockup_friend_list_search.svg)

### 2.1.3 Narrative
```gherkin
Feature: trade items

  As a signed-in user
  I want to send a friend request

  Background:
    And I am on the homepage

  Scenario: select a friend for trading
    Given I am signed in with username "USER" and password "PASSWORD"
    And I am on the "main" page
    When I press the three dots in the top right corner
    Then a dropdown is showing
    When I press the "search" text field
    Then I am able to type in a username and press the "invite"-button
    Then they will receive a friend request
  
Scenario: friend refuses the request
    Given the friend is refusing the request
    Then the pending friend request in the profile page gets deleted
  
Scenario: friend accepts request
    Given the friend is accepting the request
    Both players will see each other in the profile tab as friends
    Where they are able to trade cards
    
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
