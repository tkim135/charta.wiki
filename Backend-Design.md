# Backend Design
On this page, you will find an overview of the choices we made in our backend code that power our code behind the scenes.

## Course Data Scraper

## APIs

### <a href="https://github.com/StanfordCS194/Team3/wiki/User-Authentication"> User Authentication (RUBEN)</a>

### <a href="https://github.com/StanfordCS194/Team3/wiki/Requirements-Checker-API">Requirements Checker (KENDRA)</a>

### Recommendations
We use [firebase cloud functions](https://firebase.google.com/docs/functions) as the query the database and handle parameters passed in by users via the recommendations front-end page. 

<img src="https://github.com/StanfordCS194/Team3/raw/main/wiki/recommendationPage.png">

Once the query has been passed to the cloud function, we check to see if the query contains keywords. If the query contains keywords, we access a cache where unique words in the course descriptions for all courses are mapped to the database document IDs in which said word appears (an example entry would look something like this: `{..."physics": [Document 1, Document 4, Document 7]...}`. When keywords are passed, we access the cache and perform a substring search to first filter to the N-most relevant document IDs and then query the database on these document IDs. Once all N results have been rendered, we repeat the process to retrieve the next batch of N document IDs. This optimization serves to greatly speed up the query process because we avoid having to query the database and then perform a substring search on all documents.

When keywords are not passed as parameters, we simply send the parameters directly to the database and then return the results. When query results are sent back, we return a subset of the total results to avoid overhead in rendering the data. Each result in the data is then loaded using the <a href="https://github.com/StanfordCS194/Team3/wiki/Course">Courses</a> model.

<img src="https://github.com/StanfordCS194/Team3/raw/main/wiki/recommender_data_flow.png">


### Planner (RUBEN)

### <a href="https://github.com/StanfordCS194/Team3/wiki/Search-Function">Search Function</a>

## Database

Our database is made using [Firebase](https://firebase.google.com/?gclid=Cj0KCQiA962BBhCzARIsAIpWEL0mjtFgaIvxcyeO7ZYwHgR8yGXEz84F3QR7-Khr0fsXnUfZ-SdqA9oaAl04EALw_wcB) to collect and save users' schedules.

In Firebase, we divide up our data into two large **collections**: _classes_ (data of all classes from 2016-2017 to 2020-2021) and _users_ (saved data of users). Click the links below to see more information about the two collections.

### <a href="https://github.com/StanfordCS194/Team3/wiki/Classes-Collection">Classes Collection</a>
### <a href="https://github.com/StanfordCS194/Team3/wiki/Users-Collection">Users Collection</a>