# Installation test
The team that reviewed our project did not have any problems and seems that installation part is clear enough.

# Acceptance Test
> Pie charts in the "Aggregated Statistics" section should have titles and use multiple colors instead of just one. In the absence of titles it takes a lot longer for the user to understand what the graphs are about. Maybe use shades of blue in the charts representing all the data and shades of green in the charts representing filtered data (similarly to the polygon chart)? 

Pie charts now have titles, but we still use only one color, because we think that it looks better. The pie charts are shown only for filtered data.

> If the companies currently displayed (after filtering) have missing data (e.g. funding), values like "NaN", "NaN $", and "0 $" are shown in the table under "Aggregated Statistics".

Values 'NaN' are shown in case the filtering result is empty or all companies have missing data. 

> If the filters are selected as such that no results (startups) are returned, instead of where the chart for filtered results was before there is a blank space. For clarity it'd be better to show a message to the user.

This will be considered

> The visual side of the "seeing numbers of startups founded year-by-year" feature is not yet implemented.

Now it is implemented

> The feature to compare a specific startup's funding and number of employees to averages (aggreagated data) is kind of "hidden"/not apparent at first. To perform such a comparison the user has to filter out that specific startup using the search functionality. Also, this way some data of the filtered startup is shown twice (funding and number of employees).

This may have to do with bad formulation of the functional requirement. What was meant by that requirement, is that, there should be the possibility to compare filtered data and unfiltered data. Changes will be made in functional requirement formulation. 

# Code review

> In SortAndFilterFunctions.js' filterCompanies function it would make more sense to check if a list is empty with .length == 0 (instead of tags.length <= 0 for example) and to check that a list is not empty with .length > 0 (instead of !(tags.length <= 0)). Also, you could use a simple else block in the end because you've checked all the possibilities.

To enhance the readability of the code, the changes were made.

> In CompanyCard.js why not use the joinList function you've defined when printing out a company's tags?

joinList does not join them using comma as a separator, it takes the list of founders(as objects) and then joins the names of the founders using "|". Though, the joinlist function name may be confusing and it will be changed to joinFoundersToList.

> In CompanyCard.js two "Close" buttons are displayed to the user (top-right and bottom-right).

The bottom-right was removed.

> In CompanyCard.js maybe divide the rendering of some parts of the modal into separate functions (e.g. investors). It's quite long.

Will be considered in the future.

> In Logo.js you can avoid repetitive code by using id={props.view == 'cardView' ? "cardLogo" : "tableLogo"} instead of if-else.

Thanks for pointing out, changes were made.

> The getSubstring function in OtherFunctions.js is problematic. For example if the input of the string doesn't contain any spaces the whole input will be returned. Using input.indexOf(' ', limit * 0.9) in multiple places is also a bit odd. Why not use input.lastIndexOf(' ')?

If there are no spaces, it should return the whole input. Some changes in the function were made to make it better understandable

> Move handler methods to the end of the class in HandlerBlock.js and bring functions related to rendering near the beginning. It'd make a better reading experience since it's a long file.

Disagreed on that. Some reading about that: [https://github.com/airbnb/javascript/tree/master/react#ordering](https://github.com/airbnb/javascript/tree/master/react#ordering)

> handleTagSelect and handleStageSelect functions are basically doing the exact same thing in HandlerBlock.js. Maybe create a handleSelect function which takes an extra argument ("tag"/"stage")?

Will be thought upon in the future.

> Right now the search bar only allows a maximum of 10 characters (updateSearch function). This might bring problems with names that have the same beginning (when trying to filter out that one specific startup via search).

True, the limit was increased to 25, this should be enough.

> Look over your use of the R.clone function. For example in Card.js line 19: let newLimit = R.clone(this.state.showCount) + 20;. There is no need for deep copying since showCount is a simple integer.

Thaks for pointing out, changes in some places were made.