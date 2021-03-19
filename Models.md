Here you can find info about the models we use at Charta.

## Classes

### <a href="https://github.com/StanfordCS194/Team3/wiki/User-Course">User Course</a>

This model describes a `User Course`, i.e., a class that a user enrolls in or plans to enroll in. This is distinct from a `Course`.

### <a href="https://github.com/StanfordCS194/Team3/wiki/Course">Course</a>

This model describes a `Course`, i.e., the representation of a class in our database. Two users may have the same `Course` (e.g., CS194W), but different `UserCourses` (one could be taking the course `C/NC`, while the other for a letter grade).

## Users

### <a href="https://github.com/StanfordCS194/Team3/wiki/User">User</a>

This model describes a `User`, i.e., the representation of a user in our database. 

## Recommendations 
### <a href="https://github.com/StanfordCS194/Team3/wiki/Backend-Design#recommendations"> Generate Recommendations </a>
Represents an instance of our recommender cloud function. This is an `https.onCall` function that is triggered by the front-end of the app. It  is used to pass data between the recommendation front-end and the back-end. It also handles parsing the data passed to the recommender and forwards it to the classes database. To ensure the cloud function works as expected, run `firebase deploy --only functions` to ensure at the root folder of this project (`/team3`). This ensures the function is ready to be called (this will take about 5 minutes). The function should be redeployed any time the cloud function's logic is changed. 

To debug, running `firebase functions:shell` will start the function locally. The input data's parameters are as follows: 
* `terms: Array<string>`
* `units: Array<Number>`
* `reqs: Array<string>`
* `keywords: string`

The parameters are put into a dictionary when the function is called via the shell.

To test locally, run the shell command above and call the function like so: `recommendation({"parameter": [parameter_value1, parameter_value2, ...], "parameter2": "parameter_value"})` Note that multiple parameters are separated by a comma and all parameters need not be passed. 

Read more <a href="https://github.com/StanfordCS194/Team3/wiki/Backend-Design#recommendations">here </a> to find out more about the cloud function's logic.



