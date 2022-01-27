
# Introduction
Functional testing is a type of software testing that validates the software system against the functional requirements and specifications of the project. The goal of functional testing is to test each component and its function and compare the testing results with the expected outcome.

For the purpose of this project, the focus of this testing is frontend testing to verify the frontend functionality, GUI, and Usability and ensure that every user is protected from any bugs.

## Test Process
|   Step    | Description     |
| :-------- | :-------------: | 
|   **1**   | Understand application use cases and functions | 
|   **2**   | Identify test input or valid test data | 
|   **3**   | Compute the expected outcomes with the selected test input values |
|   **4**   | Execute test cases |
|   **5**   | Compare actual and computed expected result |


# Objectives and Tasks
## High-Level Functions
Testing the Port of Mars application will focus on the following high-level functions:

| Function       | Definition     | Example      |
| :------------- | :------------: | -----------: |
|  Mainline | Test the main functions of the application   | Can a user login with proper credentials? |
| Usability   | Test the basic usability of the application | Can a user easily navigate through the application using the provided navigation tools? |
| Accessibility | Test the accessibility of the application | Can vision-impaired users use the system? |
| Error Conditions | Test whether error messages are or need to be displayed. If an error message is displayed, determine if the message is helpful to the user. | Does an error message appear when a game disconnects to inform the user they have been disconnected? |

## Use Cases
A user can:

* Access and use the Port of Mars application across all browsers and resolutions greater and including iPad.
* Access and use the Port of Mars application if they are visually impaired.
* Login with ASUrite credentials.
* View and sign consent form with a valid email.
* Verify their email.
* Pass tutorial quiz and complete tutorial.
* Complete all required surveys.
* View their profile statistics and action items on the player dashboard.
* Join a game.
* Play with functional Bots in the case that another player is deemed idle.
* Use chat to communicate with other players in every phase of a round in the game.
* View a log of the history of events that have transpired during the duration of the game.
* Click 'Ready to Advance' to set their readiness.
* Draw the correct amount of Events based on the System Health.
* Vote during and Event requiring player interaction.
* Invest time blocks to increase System Health during the Investment phase of the game.
* Invest time blocks to purchase Resources (Culture/Science/Legacy/Finance/Government) during the investment phase of the game.
* Trade altruistically (1-0 or 0-1 trades).
* Send a Trade to other players during Trade phase.
* Cancel a Trade.
* Purchase Accomplishments with Resources during Purchase phase.
* Discard Accomplishments during Discard phase.
* In the case of Victory, view winners on Victory screen.
* In the case of Defeat or Victory, review the Mars Log on the screen in descending order
* Take an exit survey at the end of the game.

In addition to the use cases described above, ensure that conditions are valid throughout game play. For example, ensuring the conditions of a game are correct for all corner cases (e.g. are consecutive Event effects being applied correctly? Is contributed System Health being calculated and applied correctly?)

# Testing Strategy
Below are suggestions for useful tools.

## Game Dev Mode 
1. Login to the game with the developer login.
2. On the Player Dashboard, click `Join a Game`.
3. Click `Distribute Groups` button to be allocated into a game.
4. On the left side, click the round arrow button to slide out a navigation menu.
5. On the navigation menu, click `Enable DevTools`.

Once DevTools is enabled, the following shortcuts are available to use:

|   Keystroke    | Command     |
| :-------------- | :-------------: | 
|   **q**   | Reset game to Round 1. |
|   **r**   | Advance the game to the next Phase |  


## Test Data
Data recorded during the game will be delivered to the interns in CSV file format for data analysis.

## Report Bugs and Issues
For any bugs that you encounter, submit an issue on GitHub.

### Submitting a GitHub Issue

The development team utilizes GitHub's issue tracker to keep a list of issues relating to the Port of Mars application. Open questions, action items, bugs and play test notes and tasks are typically documented in the Issues section by the development team.

**Prerequisites:** own a GitHub account

|   Step    | Direction     |
| :-------- | :-------------: | 
|   **1**   | Go to the [Port of Mars GitHub repository](https://github.com/virtualcommons/port-of-mars/). | 
|   **2**   | In the horizontal tabbed menu at the top of the repository, click [Issues](https://github.com/virtualcommons/port-of-mars/issues). | 
|   **3**   | Click the green [New Issue](https://github.com/virtualcommons/port-of-mars/issues/new) button. |
|   **4**   | Populate the new issue text fields with a title and description of the issue. Be sure to label the issue appropriately. Since the focus is frontend testing, most of the time the labels will be `frontend` and `bug`. |
|   **5**   | Review your new issue, and then click the **Submit New Issue** button. |

## Cross-Browser Testing
Dev tools can be used to view the browser in different resolutions. To toggle responsive design mode in your browser: `Ctrl + Shift + M` to view the application in a responsive design mode. You can switch the device views and view the application in various resolutions.

https://www.browserling.com/

## Frontend Performance Testing
* [Page Speed](https://developers.google.com/speed) : add-on by Google; evaluates the web page and provides suggestions to minimize loading time; makes web page retrieval quicker when users access web pages using Google search engine. 
