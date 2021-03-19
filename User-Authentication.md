# Overview

This page contains all the APIs related to user authentication. We use APIs provided by [Firebase Authentication](https://firebase.google.com/docs/auth/web/password-auth) to manage our users. Almost everything is handled by Firebase; we do not store passwords, verify credentials, nor create accounts. This was done to improve security and development speed. 

Here are the three actions supported by our user authentication API.

## Sign In

This signs in a user, allowing them to use the Charta app. We use Firebase Auth's `signInWithEmailAndPassword()`. This API requires a valid email (string) and password (string greater than six characters). If there is an issue with credentials (wrong password, badly formatted email), an error is thrown.

[Here](https://firebase.google.com/docs/auth/web/password-auth) is the Firebase documentation on signInWithEmailAndPassword().

## Create User

This creates a user. We use Firebase Auth's createUserWithEmailAndPassword(). This API requires a valid email (string) and password (string greater than six characters). If there is an issue with credentials (wrong password, badly formatted email), an error is thrown.


[Here](https://firebase.google.com/docs/auth/web/password-auth) is the Firebase documentation on createUserWithEmailAndPassword().


## Sign Out

This signs out a user. We use Firebase Auth's signOut(). This API has no parameters.

[Here](https://firebase.google.com/docs/auth/web/password-auth) is the Firebase documentation on signOut().


# Status Codes and Errors
For each of these actions, here are the possible results.

### Status Code 200
Yay! This means the operation completed successfully.

### Status Code 403
Oh no! This means the API request did not have the appropriate permissions. When doing any of the above actions, make sure that the user is signed in (i.e., uid is valid) and you are accessing the appropriate documents.

### Status Code 500
Oh no! This means there was an internal server error. This is an issue with Firebase.