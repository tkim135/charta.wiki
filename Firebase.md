<a href="https://firebase.google.com/">Firebase</a> is a Backend-as-a-Service platform by Google. We use Firebase for the *entire* backend: user authentication, database, hosting, and APIs. In the past, developers had to meld together different products to handle their backend (such as the MEAN stack — MongoDB, Express, Angular, and Node.js). Using one product for everything makes developing an app much faster and easier. Moreover, since Firebase is built on Google Cloud Platform, it is fast, dependable, and robust.

To get started with Firebase, you need a Google account. To access the Charta Firebase console, you must be added by someone on the team. 




```javascript

import 'firebase/firestore';

const firebaseConfig = {
    apiKey: "AIzaSyDOPu_apH2kYsTUJta6nEWwcNzSRQ2SPQk",
    authDomain: "charta-14a8f.firebaseapp.com",
    projectId: "charta-14a8f",
    storageBucket: "charta-14a8f.appspot.com",
    messagingSenderId: "284451429792",
    appId: "1:284451429792:web:49347e70c72d2e06a098c5",
    measurementId: "G-TTG57Q09ZF"
};

// Initialize Firebase
firebase.initializeApp(firebaseConfig);