# Overview
This is the main search bar that eventually leads to a <a href="https://github.com/StanfordCS194/Team3/wiki/Search-Results">search results</a> page if the query is successful. This search bar currently only supports course code (ex. `CS 194W`) lookup, but not course title lookup or course description lookup. Successful search results only appear when the query _exactly matches_ a course code.

# Preview
This is the initial look of the search bar when the user has not clicked on or started typing in it yet.
<img src="https://github.com/StanfordCS194/Team3/blob/main/wiki/searchbar_closed.png" width=600>

Every new character that the user types leads to querying the database for a matching course code. Because the query as currently is does not match a course code, the dropdown menu expands saying `No options`.
<img src="https://github.com/StanfordCS194/Team3/blob/main/wiki/searchbar_nooptions.png" width=600>

When there is an exact match found, the dropdown menu then displays information about the course.
<img src="https://github.com/StanfordCS194/Team3/blob/main/wiki/searchbar_dropdown.png" width=600>

You can also click the arrow on the right to minimize the dropdown menu.
<img src="https://github.com/StanfordCS194/Team3/blob/main/wiki/searchbar_dismiss.png" width=600>

# Functionality
|Field/Button/View              |Purpose                                                              |Data|
|-------------------------------|---------------------------------------------------------------------|----|
|Query text field                 |User enters their course code query.      |A format along the lines of `{Subject} {Code}`. Space between subject and code is optional, and capitalization is optional. |
|Expand more arrow              |User can click the arrow depending on whether they want to see the dropdown or not.          |N/A|
|"Don't have an account?" Button|User will be redirected to the Sign In Page.                         |N/A |
|"Sign In" Button               |User will be redirected to the home page if credentials are verified.| N/A   |
