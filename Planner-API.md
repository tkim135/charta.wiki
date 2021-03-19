We use APIs provided by Firebase's Cloud Firestore to query our database. The planner API is a collection of these Firebase APIs used to add/delete classes and add/delete quarters. To learn more about Cloud Firestore, go [here](https://firebase.google.com/docs/firestore).

Below is what the planner frontend component looks like. The data in the frontend component is loaded from our database.

<img src='https://github.com/StanfordCS194/Team3/blob/main/wiki/planner.png'/>

Here are the four actions supported by the planner API.

## Add Quarter

This adds a quarter (e.g., Spring 2021) to a user's academic schedule (planner).


## Delete Quarter

This removes a quarter (e.g., Spring 2021) to a user's academic schedule (planner).


## Add Class

This adds a class (e.g., CS 194W) to a quarter in a user's academic schedule (planner).


## Delete Class

This removes a class (e.g., CS 194W) in a quarter in a user's academic schedule (planner).

