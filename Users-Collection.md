Pictured below is the _users_ collection, and the collection is split into unique hashes (ex. "C8zXI...") that Firebase calls **documents**, or units of data. In our case, each document is an individual user, and the unique hash is the key to the user's data.

<img src="https://github.com/StanfordCS194/Team3/raw/main/wiki/Firebase_user.png">

Within each document, we have the **fields** that we keep for every user.
* `email` (string): the email that user enters at the Sign-Up page
* `firstName` (string): the name that user enters at the Sign-Up page
* `quarters` (list of strings): the years+quarters the user has entered in their planner so far

For every quarter in `quarters`, there's a corresponding **collection** that has a list of classes as **documents** within. These are all classes that the user has added to the particular quarter in their planner.

<img src="https://github.com/StanfordCS194/Team3/raw/main/wiki/Firebase_usercourse.png">

In this case, the user has added MUSIC 101 to the Spring 2019 quarter in their planner, and the **fields** within the user's course document are similar to what we saw in the <a href="https://github.com/StanfordCS194/Team3/wiki/Classes-Collection">classes collection</a>, but slightly different.