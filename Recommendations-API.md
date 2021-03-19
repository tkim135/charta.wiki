We use [firebase cloud functions](https://firebase.google.com/docs/functions) as the query the database and handle parameters passed in by users via the recommendations front-end page. 

<img src="https://github.com/StanfordCS194/Team3/raw/main/wiki/recommendationPage.png">

Once the query has been passed to the cloud function, we check to see if the query contains keywords. If the query contains keywords, we access a cache where unique words in the course descriptions for all courses are mapped to the database document IDs in which said word appears (an example entry would look something like this: `{..."physics": [Document 1, Document 4, Document 7]...}`. When keywords are passed, we access the cache and perform a substring search to first filter to the N-most relevant document IDs and then query the database on these document IDs. Once all N results have been rendered, we repeat the process to retrieve the next batch of N document IDs. This optimization serves to greatly speed up the query process because we avoid having to query the database and then perform a substring search on all documents.

When keywords are not passed as parameters, we simply send the parameters directly to the database and then return the results. When query results are sent back, we return a subset of the total results to avoid overhead in rendering the data. Each result in the data is then loaded using the <a href="https://github.com/StanfordCS194/Team3/wiki/Course">Courses</a> model.

<img src="https://github.com/StanfordCS194/Team3/raw/main/wiki/recommender_data_flow.png">

# Status Codes and Errors

For each of these actions, here are the possible results.

## Status Code 200
Yay! This means the operation completed successfully.

## Status Code 403
Oh no! This means the API request did not have the appropriate permissions. When doing any of the above actions, make sure that the user is signed in (i.e., uid is valid) and you are accessing the appropriate documents.

## Status Code 500
Oh no! This means there was an internal server error. This is an issue with Firebase. Ensure that the parameters being to the sent to the cloud function are valid and well-formed. More information about formatting the data can be found <a href="https://github.com/StanfordCS194/Team3/wiki/GenerateRecommendations">here</a>.
