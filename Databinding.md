# Databinding
## Exercise 1 - data binding
### List all places with databindind
- Show all places together with a button for each one in a html table, like this:

|Title|Latitude|Longitude||
|-----|--------|---------|---|
|...  |...     |...      |__details-button__|
|...  |...     |...      |__details-button__|

- When clicking the button, show an `alert("Nothing to see here. Move on...")`

### Show details for one place
- Implement the details button. When the button is clicked, show the details for the selected place

### BONUS: Showing and hiding elements
- Show either the list, or details view. Not both at the same time.
- Avoid showing content in a "half-drawed" state before it is databound. (This is also referred to as FOUC - Flash Of Unrendered Content)

## Exercise 2 - components
### Create components for the page

|Component|
|---------|
|List of all places|
|Details for a place|
|Create a new place|

??? BONUS: load template dynamically

- Create components, and data-bind="component: currentComponent" binding to swap out DOM elements. (Changing pages)
- &lt;form&gt; for editing
- POST to server with $.ajax(...)
