This is an `https.onCall` function that is triggered by the front-end of the app. It  is used to pass data between the recommendation front-end and the back-end. It also handles parsing the data passed to the recommender and forwards it to the classes database. To ensure the cloud function works as expected, run `firebase deploy --only functions` at the root folder of this project (ex: `/team3`). This ensures the function is ready to be called (this will take about 5 minutes). The function should be redeployed any time the cloud function's logic is changed. 

Below is the function definition for `generateRecommendations`, as found in `/functions/index.js`: 

```javascript 
exports.recommendation = functions.https.onCall((data, context) => {
...
}
```
The input `data` parameters are as follows: 
* `terms: Array<string>`
* `units: Array<Number>`
* `reqs: Array<string>`
* `keywords: string`

The `context` parameter that is also passed in is optional and contains user authentication information. This parameter is unused for our purposes, but read  <a href="https://firebase.google.com/docs/functions/callable">here</a> for more information.

The parameters are put into a dictionary when the function is called. To test locally, run `firebase functions:shell` at the root of the project (ex `/team3`) and call the function like so: `recommendation({"parameter": [parameter_value1, parameter_value2, ...], "parameter2": "parameter_value"})` Note that multiple parameters are separated by a comma and all parameters need not be passed. 

Read more <a href="https://github.com/StanfordCS194/Team3/wiki/Backend-Design#recommendations">here </a> to find out more about the cloud function's logic.
