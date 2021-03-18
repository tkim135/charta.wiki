Pictured below is the _classes_ collection, and the collection is split into the 6-digit unique identifiers that Firebase calls **documents**, or units of data. In our case, each document is an individual class, and the 6-digit numbers in the middle column are the unique course IDs that identify every class. The reason that these 6-digit course IDs are our unique identifiers instead of, say, class codes (i.e. "CS 106A") is that many courses are cross-listed and would therefore be repeated in our database if we were to store every class code as an individual document.

<img src="https://github.com/StanfordCS194/Team3/raw/main/wiki/Firebase_course_data_structure.png">

Within each document, we have the **fields** that we keep for every course.
* `Codes` (list of strings): a list of class code(s) that includes all cross-listed class codes
* `Description` (string): the class descriptions that appear on ExploreCourses
* `GER` (list of strings): school-wide undergraduate requirements (WAYS)
* `Grading Basis` (integer): the grading basis of the class
* `Min/Max Units` (integers): the min/max units at which the class can be taken
* `StudyPartners` (_optional_, list of strings): the IDs of users that have signed up to be in a study group for this class
* `Terms` (list of strings): the years+quarters the class has and will be offered
* `Title` (string): title of the class