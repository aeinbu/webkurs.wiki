# Routing
## Exercise 1
### Using browser back and forward buttons in app
- Set up routing with the following routes

|Route|Action|
|-----|------|
|`#/places`|List all places|
|`#/places/id=123`|Details for id=123|
|`#/places/register`|Register new place|

- Use these routes to for in-app navigation, storing the current state in the URL
- This should enable you to navigate back and forth through the application.

### Enable entering the app at any address
- You might notice that the app doesn't work correctly starting at certain URLs, like `#/places/id=123`. (Where 123 is a valid place.id)
- Why is this, and how can this be resolved?
- Look at using promises to fix the problem
```
bower install q#~1.4 --save
```

### BONUS: Refactor the clientside code
- Evolve your clientside architecture in such a way that it is very easy to:
  - add new components
  - automatically require the files needed for the components
  - set up a route leading to that component
