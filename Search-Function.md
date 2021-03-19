# Search Function (src/components/searchbar.tsx)

The search function of the main search bar in the website's header currently only accepts course codes (ex. `CS 194W`) as inputs, and entering the course title or course description will not lead to any query results in the dropdown. Furthermore, the user's query needs to form an exact match with the course code (ex. `CS 194W` will give a dropdown of query results, but entering the substring `CS 19` will simply return `No options` in the dropdown). This is due to Firebase's lack of native function for substring queries.

Therefore, the `suggestions` array in the `SearchBarState` defined below will often have at most 1 value (since there is often only one matching course with a particular course code). The exception occurs when a single course code has been used by multiple courses over the years (ex. `ME 104` returns 2 suggestions in the dropdown, from which the user has to select one).

## State Definition and Constructor
Three variables are useful for maintaining the search bar's state.
```javascript
interface SearchBarState {
    open: boolean, // whether the user has clicked or is typing in the searchbar
    suggestions: Array<Course>, // array of matches with the user's query
    query: string // user's query
}
```

Initially in the constructor, the three variables are set to `{open: false, suggestions: [], query: ''}`.

## `private convertCourseCodeFormat(value: string)`
The `value` argument in this function is the user's query, and this function converts the user's query to the `{Subject} {Number}` format if the user entered `{Subject}{Number}`. In other words, if the user entered `CS194` without the space, this function will add the space and make the string `CS 194`. This means that the user can input any one of `cs194`, `cs 194`, `CS194`, or `CS 194` as valid queries. (Capitalization is dealt with in <a href="https://github.com/StanfordCS194/Team3/wiki/Search-Function#async-oninputchangeevent-object-value-string">`onInputChange`</a>.)

## `async onInputChange(event: object, value: string)`
Again, the `value` argument in this function is the user's query. This function calls <a href="https://github.com/StanfordCS194/Team3/wiki/Search-Function#private-convertcoursecodeformatvalue-string">`convertCourseCodeFormat`</a> and immediately makes the queried course code uppercase. The function then makes an API call to the Firebase database, where an exact match for course codes is searched. The exact API calls is `array-contains`, since course codes are stored in an array named `Codes` inside every course in the database. In other words, the `array-contains` Firebase API call loops through all the courses in the database, checks the `Codes` array within each course for an exact match to the query string.

This `onInputChange` function is called every time a new character is typed in the search bar, since the exact string match necessitates checking after every character change. If a match is found, a <a href="https://github.com/StanfordCS194/Team3/wiki/Course">Course</a> object is created and pushed to the `suggestions` array. Then, the search bar's state is updated to have the new `suggestions` array in `this.state.suggestions` and the user's original query stored in `this.state.query`.