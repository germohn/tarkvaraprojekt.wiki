# Installation test
The team that review our project did not have any problems and seems that installation part is clear enough.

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


