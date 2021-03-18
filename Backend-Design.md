# Authentication

# Requirement Checking

# Database

Our database is made using [Firebase](https://firebase.google.com/?gclid=Cj0KCQiA962BBhCzARIsAIpWEL0mjtFgaIvxcyeO7ZYwHgR8yGXEz84F3QR7-Khr0fsXnUfZ-SdqA9oaAl04EALw_wcB) to collect and save users' schedules.

Attached is an image to visualize the components of our database.

<img src="https://github.com/StanfordCS194/Team3/raw/main/wiki/Firebase_course_data_structure.png">

In Firebase, we divide up our data into two large **collections**: _classes_ (data of all classes from 2016-2017 to 2020-2021) and _users_ (saved data of users). Pictured above is the _classes_ collection, and the collection is split into the 6-digit unique identifiers that Firebase calls **documents**, or units of data. In our case, each document is an individual class, and the 6-digit numbers in the middle column are the unique course IDs that identify every class. The reason that these 6-digit course IDs are our unique identifiers instead of, say, class codes (i.e. "CS 106A") is that many courses are cross-listed and would therefore be repeated in our database if we were to store every class code as an individual document.

Within each document, we have the **fields** that we keep for every course.
* Codes (list of strings): a list of class code(s) that includes all cross-listed class codes
* Description (string): the class descriptions that appear on ExploreCourses
* GER (list of strings): school-wide undergraduate requirements (WAYS)
* Grading Basis (integer): the grading basis of the class
* Min/Max Units (integers): the min/max units at which the class can be taken
* StudyPartners (list of strings): the IDs of users that have signed up to be in a study group for this class
* Terms (list of strings): the years+quarters the class has and will be offered
* Title (string): title of the class