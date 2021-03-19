Allowing users to create and save their academic plan without anyone else looking is central to Charta. Thus, user data and authentication is critical. Firebase has a built-in library for <a href="https://firebase.google.com/docs/auth">user authentication</a>, which we use.

When a user signs in or creates an account, a [Firebase User](https://firebase.google.com/docs/reference/js/firebase.User) is returned. This class has properties such as `email` and `uid`, which we reference in the frontend. Additionally, it has methods, such as `updateEmail()`, which we also use.

We use the provided Firebase User class for several reasons. First, it is automatically integrated with Firebase Authentication. For example, calling `signInWithEmailAndPassword()` returns a Firebase User. Additionally, Firebase User has a security level that would be hard to replicate.


To learn more, see the <a href="https://github.com/StanfordCS194/Team3/wiki/Backend-Design#database">Database</a> page, or specifically the <a href="https://github.com/StanfordCS194/Team3/wiki/Users-Collection">Users Collection</a> sub-page within.