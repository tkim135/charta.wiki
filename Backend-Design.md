# Backend Design
On this page, you will find an overview of the choices we made in our backend code that power our code behind the scenes.

## Course Data Scraper

## APIs

### User Authentication (RUBEN)

### Requirements Checker (KENDRA)

### Recommendations (ABI)
We use [firebase cloud functions](https://firebase.google.com/docs/functions) to query the database and handle parameters passed in by users via the recommendations front-end. 

<img src="https://github.com/StanfordCS194/Team3/raw/main/wiki/recommendationPage.png">

### Planner (RUBEN)

### Search Function (TONY)

## Database

Our database is made using [Firebase](https://firebase.google.com/?gclid=Cj0KCQiA962BBhCzARIsAIpWEL0mjtFgaIvxcyeO7ZYwHgR8yGXEz84F3QR7-Khr0fsXnUfZ-SdqA9oaAl04EALw_wcB) to collect and save users' schedules.

In Firebase, we divide up our data into two large **collections**: _classes_ (data of all classes from 2016-2017 to 2020-2021) and _users_ (saved data of users). Click the links below to see more information about the two collections.

### <a href="https://github.com/StanfordCS194/Team3/wiki/Classes-Collection">Classes Collection</a>
### <a href="https://github.com/StanfordCS194/Team3/wiki/Users-Collection">Users Collection</a>