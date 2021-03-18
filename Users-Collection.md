Pictured below is the _users_ collection, and the collection is split into unique hashes (ex. "C8zXI...") that Firebase calls **documents**, or units of data. In our case, each document is an individual user, and the unique hash is the key to the user's data.

<img src="https://github.com/StanfordCS194/Team3/raw/main/wiki/Firebase_user.png">

Within each document, we have the **fields** that we keep for every user.
* `email` (string): the email that user enters at the Sign-Up page
* `firstName` (string): the name that user enters at the Sign-Up page
* `quarters` (list of strings): the years+quarters the user has entered in their planner so far

For every quarter in `quarters`, there's a corresponding **collection** that has a list of classes as **documents** within. These are all classes that the user has added to the particular quarter in their planner.

<img src="https://github.com/StanfordCS194/Team3/raw/main/wiki/Firebase_usercourse.png">

In this case, the user has added MUSIC 101 to the Spring 2019 quarter in their planner, and the **fields** within the user's course document are similar to what we saw in the <a href="https://github.com/StanfordCS194/Team3/wiki/Classes-Collection">classes collection</a>, but slightly different.

* `code` (string): the specific, _unique_ class code that the user is taking the class for
* `grade` (string): the user's grade in the class (empty string if no grade entered by user)
* `id` (string): the 6-digit unique identifier of the class; same as the **document** key
* `reason` (string): the user's reason for taking the class (empty string if no reason entered by user)
* `title` (string): title of the class
* `units` (integer): the number of units the user entered for the class
* `ways` (string): the WAYS requirement that the user chose to use this class for (empty string if none entered by user); used for the requirements tracker in the home page