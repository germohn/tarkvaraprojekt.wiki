# Code review

# Installation test
* `./gradlew :core:bootRun` did not seem to work in Windows, `gradlew :core:bootRun` did.
* We were not able to start the applications android version

# Acceptance test
* UC 5 - Creating an account was problematic. Got the message, that something went wrong, tried again several times and after that received two emails.
* It is possible to register a user with username and organisation contaning only of symbols or numbers.
* It is possible to set a file with extension .txt as profile picture.
* UC 1 - Did not see the possibility to give a team member only observing permission
* UC 2 - Creating a meeting was also problematic, got the error message several times which said "Something went wrong". Also, should it be possible to create a meeting thats date was in the past? For example "Something went wrong" when trying to create a meeting with past date but the meeting still exists (Error messages : access denied from server).

* When creating a meeting as a team leader then the leader's team is added to the meeting by default. But it is possible to add the team members to the meeting even though they are already added. Does it have to be so?
* Did not see the possibility to change the decisions as a team leader (5. iv)
* When team leader creates a team and adds memebers to the team and team members have the application opened at the same time then the created team appears on their page only when refreshing the page.
* It is possible to see all the exisiting users in the system, for example when searching from dropdown.
* When clicking "View" on the Decision view then the detailed view will hide under the menu when reducing the
window horizontally.
* UC 5 - As a team leader it is not possible to cancel the Decision when it is created.
* Not possible to log out in proper way.

## Suggestions

* When creating a meeting and selecting a person from dropdown then the selected person still appears in the 
dropdown. Mabye it would be better if it wouldn't.
* Mabye it is good to have an option to navigate using arrows in the dropdowns.