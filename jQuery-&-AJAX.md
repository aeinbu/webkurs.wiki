# jQuery & AJAX
## Exercise 1 - out of band requests
### Install jQuery
```
bower install jquery --save
```
- ??? special instructions for using jQuery with require.js?

### Retrieve a list of all places from the server
- Use an out-of-band request using `$.ajax(...)`. (The URL path is `/api/places`)
- Write out the results to the console
- Test in a browser, and see the results in the console window

## Exercise 2 - Manipulating the DOM
### Show all titles on a webpage
- List all the titles by adding new DOM elements
- You can create and add `<div>` tags to the page using jQuery

## Exercise 3 - Events
### User interaction
1. Add two buttons to index.html
   - Fetch all places button
   - Register new place button 
2. Add an event listener for each button's click event
   - Fetch all places button -> load places with the AJAX request from Exercise 1
   - Register new place button -> alert("Sorry, I can't do that yet!");
3. Test in browser by navigating to `/index.html` and click the buttons???
