# Overview
This is the main screen of any search result for a class. Beyond these features outlined within the course card below, you have the option to use the <a href="https://github.com/StanfordCS194/Team3/wiki/Search-Bar">search bar</a> to search for more courses again.
# Preview
This is what the page looks like when the user first arrives.

<img src="https://github.com/StanfordCS194/Team3/blob/main/wiki/searchcourse.png" width=600>

<br><br><br>

Once the user clicks the `Add to Academic Plan` button, the following dialog appears.

![](https://github.com/StanfordCS194/Team3/blob/main/wiki/searchresults_dialog.png)
# Functionality
|Field/Button/View              |Purpose                                                              |Data|
|-------------------------------|---------------------------------------------------------------------|----|
|Expand more arrow on the right side of the `Terms Offered` box                   |User can expand or minimize the list of the course's offered terms.      |N/A|
|`Find Study Groups` button                 |Clicking on this button redirects the page to the corresponding <a href="https://github.com/StanfordCS194/Team3/wiki/Study-Groups">study groups</a> page.          |N/A|
|`Add to Academic Plan` Button|Clicking on this button will make the <a href="https://github.com/StanfordCS194/Team3/wiki/Search-Results-Dialog">dialog to add courses to the planner</a> appear.                   |N/A |
|Course code dropdown in dialog|**_(REQUIRED)_** Prompts the user to choose among the options among possible course code(s) (multiple if the course is cross-listed).                  |string of format `{Subject} {Code}` |
|Quarter selection dropdown in dialog|**_(REQUIRED)_** Prompts the user to choose among the options among possible quarters to take the class. The possible quarters are the intersection between (1) the terms the class is offered and (2) the terms in the user's planner.             |string of format `{Season} {Year}` |
|Unit text input in dialog|**_(REQUIRED)_** Prompts the user to select the number of units to take the class. Needs to be a valid number within the range displayed in the `Units:` section of the course card.            |integer between 0 and 10 |
|WAYS text input in dialog|**_(OPTIONAL)_** Prompts the user to select the WAYS requirement for which to use the class. Needs to be a valid WAYS that the class is offered for.            |valid WAYS requirement of the form `WAY-<name of ways>` |
|`Cancel` button in dialog|Cancels the dialog.                  |N/A |
|`Add` button in dialog|Adds the course to the planner.                  |N/A |