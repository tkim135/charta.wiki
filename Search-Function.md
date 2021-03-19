# Search Function (src/components/searchbar.tsx)

Four variables are kept as part of the search bar's state.
```javascript
interface SearchBarState {
    loading: boolean,
    open: boolean,
    suggestions: Array<Course>,
    query: string
}
```

