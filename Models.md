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
### <a href="https://github.com/StanfordCS194/Team3/wiki/GenerateRecommendations">GenerateRecommendations</a>
This represents an instance of our recommender cloud function, an `https.onCall` function that is triggered by the front-end of the app.
