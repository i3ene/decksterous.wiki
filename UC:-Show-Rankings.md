# 1 Show Rankings

## 1.1 Brief Description
Every user has the option to look at the rankings and leaderboard.

- players needed
- description: show rankings
- location: button in the side navigation bar
- time: whenever a user wants to look at the leaderboard


# 2 Flow of Events
## 2.1 Basic Flow
- User clicks on the 'Ranking' button
- User can see the leaderboard and rankings

### 2.1.1 Activity Diagram

![Diagram](https://i3ene.github.io/decksterous/diagrams/activity_show_rankings.drawio.svg)

### 2.1.2 Mock-up

![Mockup](https://i3ene.github.io/decksterous/diagrams/mockup_rankings.png)

### 2.1.3 Narrative
```gherkin
Feature: show rankings

  As a signed-in user
  I want to see the leaderboard and rankings

  Background:
    And I am on the homepage

  Scenario: show the rankings
    Given I am signed in with username "USER" and password "PASSWORD"
    And I am on the "main" page
    When I press the "ranking" button
    Then I am on the "ranking" page
    And I see the rankings and leaderboard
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
