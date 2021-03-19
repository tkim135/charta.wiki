# Overview 

We use APIs provided by Firebase's Cloud Firestore to query our database. The planner API is a collection of these Firebase APIs used to add/delete classes and add/delete quarters. To learn more about Cloud Firestore, go [here](https://firebase.google.com/docs/firestore).

Below is what the planner frontend component looks like. The data in the frontend component is loaded from our database.

<img src='https://github.com/StanfordCS194/Team3/blob/main/wiki/planner.png'/>

Here are the four actions supported by the planner API.


## Add Quarter

This adds a quarter (e.g., Spring 2021) to a user's academic schedule (planner). Here is how we add a new quarter for a user.

[addQuarter()](https://github.com/StanfordCS194/Team3/blob/7810602e699978f87b4268910875beb4aaed536f/charta/src/components/planner.tsx#L237)

And here is the relevant code chunk in addQuarter()

``` javascript

let uid = firebase.auth().currentUser?.uid;
const db = firebase.firestore();

// create a document in /users/{uid}/{quarter} named "ignore" with a field "ignore = true"
db.collection(`users/${uid}/${quarter}`).doc("ignore").set({ignore: "true"})

// more code

// updated the quarters array in the user's account

const userRef = db.collection('users').doc(uid);
await userRef.update({quarters: quarters });

```

The uid is a unique identifier for each user. Because it is necessary to add at least one document when a collection in Cloud Firestore is created, a dummy document named "ignore" is added. This file will be ignored by the UI.


## Delete Quarter

This removes a quarter (e.g., Spring 2021) to a user's academic schedule (planner). Here is how a remove a quarter for a user.

[deleteQuarter()](https://github.com/StanfordCS194/Team3/blob/7810602e699978f87b4268910875beb4aaed536f/charta/src/components/planner.tsx#L210)

```javascript

const db = firebase.firestore();
let uid = firebase.auth().currentUser?.uid;
const userRef = db.collection('users').doc(uid);
const doc = await userRef.get();

let quarters = doc.data()?.quarters;
let index = quarters.indexOf(quarter);
if (index !== -1) quarters.splice(index, 1);
await db.collection("users").doc(uid).update({quarters: quarters});

// iterate over all documents and delete them
this.deleteCollection(`users/${uid}/${quarter}`);

```


## Add Class

This adds a class (e.g., CS 194W) to a quarter in a user's academic schedule (planner).


## Delete Class

This removes a class (e.g., CS 194W) in a quarter in a user's academic schedule (planner).



# Status Codes and Errors

For each of these actions, here are the possible results.


### Status Code 200

Yay! This means the operation completed successfully.


### Status Code 403

Oh no! This means the API request did not have the appropriate permissions. When doing any of the above actions, make sure that the user is signed in (i.e., uid is valid) and you are accessing the appropriate documents.


### Status Code 500

Oh no! This means there was an internal server error. This is an issue with Firebase.




