# Search Function (src/components/searchbar.tsx)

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

## ```javascript 
private convertCourseCodeFormat(value: string)```