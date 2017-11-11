## UC1 - Tabular view [#1](https://github.com/urbanikm/tarkvaraprojekt/issues/1)
### Preconditions
* User is on tabular view tab
### Primary actor
User
### Main scenario
1. User can see following for each startup: name(string), logo(image), description(string), tags(list of strings), no of employees (integer), funding (monetary), stage (discrete value), year of founding (integer)

## UC2 - Card view [#2](https://github.com/urbanikm/tarkvaraprojekt/issues/2)
### Preconditions
* User is on card view tab
### Primary actor
User
### Main scenario
1. User can see following for each startup: logo (image), name (string), description (string), funding (monetary) and “Show more” (button)  

## UC3.1 - Sorting startups by name [#3](https://github.com/urbanikm/tarkvaraprojekt/issues/3)
### Preconditions
* User is on the card or tabular view
* User is able to see startups sorted by some other field
### Primary actor
User
### Main scenario
1. User clicks on “Name”
2. User is able to see the startups sorted by name in ascending order

## UC3.2 - Sorting startups by name [#3](https://github.com/urbanikm/tarkvaraprojekt/issues/3)
### Preconditions
* User is on the card or tabular view
* User is able to see the startup sorted by name in ascending order.
### Primary actor
User
### Main scenario
1. User clicks on “Name” button (table header field).
2. User is able to see startups sorted by name in descending order.

## UC4 - Filtering startups by the name [#4](https://github.com/urbanikm/tarkvaraprojekt/issues/4)
### Preconditions
* User is on the card or tabular view
### Primary actor
User
### Main scenario
1. User clicks on “Search” field.
2. User types in name or part of name of the startup.
3. User is able to see the startup displayed when it exists.
### Alternative scenario
1. User clicks on “Search” field.
2. User types a keyword.
3. User is able to see a text “No results found” on the white backgound.

## UC5 - Filtering startups by tags [#5](https://github.com/urbanikm/tarkvaraprojekt/issues/5)
### Preconditions
* User is on the card or tabular view
### Primary actor
User
### Main scenario
1. User clicks on “Tags” button.
2. User selects tag(s) that he/she wants the startups to be filtered by.
3. User is able to see the number of selected tags next to the “Tags” button.
4. User is able to see statups filtered by the selected tags (those startups that doesn't have any tags are not shown).
5. User is able to see which filters she/he has applied

## UC6 - tags ordering [#14](https://github.com/urbanikm/tarkvaraprojekt/issues/14)
### Preconditions
* User is on the card, tabular or aggregated statistics view.
### Primary actor
User
### Main scenario
1. User click on the "Tags" button
2. User can see set of most popular tags ordered alphabetically

## UC7 - Clearing filter(s) when filtering by the tags [#6](https://github.com/urbanikm/tarkvaraprojekt/issues/6)
### Preconditions
* User is on the card or tabular view.
* User has selected one or more tag filters.
* User is able to see the number of selected tags next to the “Tags” button.
* User is able to see startups  filtered by the selected tags.
* User is able to see which filters she/he has applied
### Primary actor
User
### Main scenario
1. User clicks on “Tags” button.
2. User clicks on “Clear filters” button.
3. User is able detect that she/he has applied no filters
4. User can see the initial state (accoding to tags)
### Alternative scenario
1. User clicks on “Tags” button.
2. User deselects one or more selected tags manually.
3. User is able to distinguish weather he/she has deselected a filter
4. User is able to see the initial state or the startups order changed.

## UC8.1 - Sorting startups by amount of funding [#7](https://github.com/urbanikm/tarkvaraprojekt/issues/7)
### Preconditions
* User is on the card or tabular view.
* User sees the startups sorted by another field
### Primary actor
User
### Main scenario
1. User clicks on “Funding”.
2. User can see startups sortered by fundings in descending order (startups with no funding are shown last)

## UC8.2 - Sorting startups by amount of funding [#7](https://github.com/urbanikm/tarkvaraprojekt/issues/7)
### Preconditions
* User is on the card or tabular view.
* User sees the startups sorted by funding in descending order
### Primary actor
User
### Main scenario
1. User clicks on “Funding”.
2. User can see startups sortered by fundings in ascending order (startups with no funding are shown last)

## UC9.1 - Filtering results by combining stages tags [#8](https://github.com/urbanikm/tarkvaraprojekt/issues/8)
### Preconditions
* User is on the card or tabular view
### Primary actor
User
### Main scenario
1. User clicks on “Stage” button.
2. User sees the list of stages
3. User selects one or more stage option
4. User is able to distinguish which stages he/she has chosen
5. User is able to see the number of selected stages next to the “Stage” button.
6. User can see the startups filtered by the stages (startups with no stage info are not shown)
### Alternative scenario
1. User clicks on “Stage” button.
2. User sees the list of stages
3. User selects one or more stage option
4. User is able to distinguish which stages he/she has chosen
5. User is able to see the number of selected stages next to the “Stage” button.
6. User can see the text “no results” 

## UC10 - Stages sorting order [#9](https://github.com/urbanikm/tarkvaraprojekt/issues/9)
### Preconditions
* User is in one of the tabs provided
### Primary actor
User
### Main scenario
1. User clicks on "Stage" button.
2. User can see the stages listed from the earliest stage to the latest stage

## UC11 - Clearing filter(s) when filtering by the stages [#10](https://github.com/urbanikm/tarkvaraprojekt/issues/10)
### Preconditions
* User is on the card or tabular view.
* User has selected one or more stage filters.
* User is able to see the number of selected stages next to the “Stage” button.
* User is able to distinguish which stages he/she has chosen
* User is able to see startups’ filtered by the selected stages.
### Primary actor
User
### Main scenario
1. User clicks on “Stage” button.
2. User clicks on “Clear filters” button.
3. User is able to see the startups in initial state (accoding to stages)
### Alternative scenario
1. User clicks on “Stage” button.
2. User deselects one or more selected stages manually.
3. User is able to see initial state (accoding to stages) or the startups order changed.

## UC12.1 - Sorting startups’ by number of employees [#11](https://github.com/urbanikm/tarkvaraprojekt/issues/11)
### Preconditions
* User is on the card or tabular view.
* User is able to see the startup sorted by some other field.
### Primary actor
User
### Main scenario
1. User clicks on “Employees”.
2. User is able to see the startups sorted by number of employees in descending order (startups with no employees info are shown last)

## UC12.2 - Sorting startups’ by number of employees [#11](https://github.com/urbanikm/tarkvaraprojekt/issues/11)
### Preconditions
* User is on the card or tabular view.
* User is able to see the startup sorted by number of employees in descending order (startups with no employees info are shown last).
### Primary actor
User
### Main scenario
1. User clicks on “Employees”.
2. User is able to see the startups sorted by number of employees in ascending order.

## UC13.1 - Sorting startups’ by the year of foundation [#12](https://github.com/urbanikm/tarkvaraprojekt/issues/12)
### Preconditions
* User is on the card or tabular view.
* User is able to see the startup sorted by some other field.
### Primary actor
User
### Main scenario
1. Users clicks on “Founding”.
2. User is able to see the startups sorted by the year of foundation in descending order (startups with no year of foundation are shown last).

## UC13.2 - Sorting startups’ by the year of foundation [#12](https://github.com/urbanikm/tarkvaraprojekt/issues/12)
### Preconditions
* User is on the card or tabular view.
* User is able to see the startup sorted by the year of foundation in descending order.
### Primary actor
User
### Main scenario
1. Users clicks on “Founding”.
2. User is able to see the startups sorted by the year of foundation in ascending order (startups with no year of foundation are shown last).

## UC15 - Viewing all startups  [#13](https://github.com/urbanikm/tarkvaraprojekt/issues/13)
### Preconditions
* User is on the card or tabular view
* There user sees first 10 rows/tabs of the result
### Primary actor
User
### Main scenario
1. User clicks on “Show all” button
2. User is able to see all the results 
### Alternative scenario
1. User does not see the “Show all” button, because there are less than 10 or exactly 10 rows/tabs to show

## UC18 - Aggregated statistics [#15](https://github.com/urbanikm/tarkvaraprojekt/issues/15)
### Preconditions
* User is on the table/card view
### Primary actor
User
### Main scenario
1. User navigates to the aggregated statistics view
2. User can see the average and total funding
3. User can see average and total number of employees
4. User can see numbers of startups founded year-by-year
5. USer can see which tags are most popular among startups

## UC23 - Viewing and comparing selected data [#15](https://github.com/urbanikm/tarkvaraprojekt/issues/15)
### Preconditions
* User is on the aggregated statistics view
### Primary actor
User
### Main scenario
1. User selects and applies a filter 
2. User is able to see the comparison of overall total funding and total funding of the statups that match the selected filter
3. User is able to see the comparison of overall average funding and average funding of the startups that match the filter

## UC24 - Navigationg between the views [#16](https://github.com/urbanikm/tarkvaraprojekt/issues/16)
### Preconditions
* User is on the table view
### Primary actor
User
### Main scenario
1. User uses the tab changhing button to move to tab view.
2. User now sees the table view

## UC25 - distinguishing sorting and filtering [#3](https://github.com/urbanikm/tarkvaraprojekt/issues/3) [#4](https://github.com/urbanikm/tarkvaraprojekt/issues/4) [#5](https://github.com/urbanikm/tarkvaraprojekt/issues/5) [#7](https://github.com/urbanikm/tarkvaraprojekt/issues/7) [#8](https://github.com/urbanikm/tarkvaraprojekt/issues/8) [#19](https://github.com/urbanikm/tarkvaraprojekt/issues/19) [#11](https://github.com/urbanikm/tarkvaraprojekt/issues/11) [#12](https://github.com/urbanikm/tarkvaraprojekt/issues/12)
### Preconditions
* User is on the prefferred view
### Primary actor
User
### Main scenario
1. User applies filter
2. User can see all the selected stages under selected stages section and all the selected tags under selected tags section