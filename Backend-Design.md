# Backend Design
On this page, you will find an overview of the choices we made in our backend code that power our code behind the scenes.

## APIs

### <a href="https://github.com/StanfordCS194/Team3/wiki/User-Authentication"> User Authentication</a>

This page contains all the APIs related to user authentication.

### <a href="https://github.com/StanfordCS194/Team3/wiki/Requirements-Checker-API">Requirements Checker</a>

This page contains all the APIs related to our Requirements Checker.

### <a href="https://github.com/StanfordCS194/Team3/wiki/Recommendations-API">Recommendations</a>

This page contains all the APIs related to our course recommendations algorithm.

### [Planner](https://github.com/StanfordCS194/Team3/wiki/Planner-API)

This page contains all the APIs related to our academic planner.

### <a href="https://github.com/StanfordCS194/Team3/wiki/Search-Function">Search Function</a>

This page contains all the APIs related to searching courses.

## Database

Our database is made using [Firebase](https://firebase.google.com/?gclid=Cj0KCQiA962BBhCzARIsAIpWEL0mjtFgaIvxcyeO7ZYwHgR8yGXEz84F3QR7-Khr0fsXnUfZ-SdqA9oaAl04EALw_wcB) to collect and save users' schedules.

In Firebase, we divide up our data into two large **collections**: _classes_ (data of all classes from 2016-2017 to 2020-2021) and _users_ (saved data of users). Click the links below to see more information about the two collections.

### <a href="https://github.com/StanfordCS194/Team3/wiki/Classes-Collection">Classes Collection</a>
### <a href="https://github.com/StanfordCS194/Team3/wiki/Users-Collection">Users Collection</a>

<br>

Read this following article to learn about how our data was scraped and uploaded to the database.
### <a href="https://github.com/StanfordCS194/Team3/wiki/Scraping-Process">Scraping Process</a>