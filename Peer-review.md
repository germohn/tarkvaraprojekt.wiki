# Code review   
    

BE - Nicely structured code looks fine. I liked the comments for data models. The only constructive feedback I can give is that maybe tabulate the queries little better. Otherwise looks like typical spring code.   
   

FE - Would like to see little more structure to the components. Some subdirectories would be great. A lot of in file CSS, Maybe use Less when you already install it as a package. For me, it was weird to see statically typed js functions. Kind of defeats the purpose of dynamically/un-typed language in my opinion. Some of commented code has made it into the remote repository. Lot of console logs as well. And finally, I suggest converting the react.components which only contain render function into functional components for better performance and cleaner code.   
   
# Installation test
* `./gradlew :core:bootRun` did not seem to work in Windows, `gradlew :core:bootRun` did.
* We were not able to start the applications android version

# Acceptance test
* UC 5 - Creating an account was problematic. Got the message, that something went wrong, tried again several times and after that received two emails.
* It is possible to register a user with username and organisation contaning only of symbols or numbers.
* It is possible to set a file with extension .txt as profile picture.
* UC 1 - Did not see the possibility to give a team member only observing permission. Users did not receive a notification nor email to join the team. To see the team in the left panel, users had to refresh the page. 
* UC 2 - Creating a meeting was also problematic, got the error message several times which said "Something went wrong". (meeting time was in the past and some users were added as team and also individually). Also, should it even be possible to create a meeting with date in the past?. Or should it be possible to add the team members also individually? 

## Suggestions
* When creating a meeting and selecting a person from dropdown then the selected person still appears in the 
dropdown. Mabye it would be better if it wouldn't.
* Fields do not reset after submitting
* Mabye it is good to have an option to navigate using arrows in the dropdowns.
* It is possible to see all the exisiting users in the system, for example when searching from dropdown, 
* When clicking "View" in the Decision view, the detailed view will hide under the menu when reducing the
window size horizontally.
* Not possible to log out in proper way.