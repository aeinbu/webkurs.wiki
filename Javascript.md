## Javascript
### Exercise 1 - Types
1. Install git-cmd and node.js
2. Create ctor for Place
   - Properties:
     - id
     - title
     - geographical coordinates (lat/lon)
     - ??? entity type
   - Methods:
     - override the toString method
   - Create a Location, write it to the console and test in node.js
3. Create ctor for Home, Sight, Shop.
   - They should be subtypes of Place
   - ??? They should override the entity type (type="home|business|shop")
   - Additional properties for Home:
     - who lives here
   - Additional properties for Business:
     - none
   - Additional properties for Shop:
     - what do they sell
     - opening hours
   - Create one of each type, write them to the console and test in node.js

### Exercise 2 - Modules and loaders
1. npm install bower --save-dev
2. ??? Implement a module loader - require.js?
??? Can this be tested in node.js, or do we need to set up a webpage to test this?

### Exercise 3 - Use bower to retrieve an external library
1. Magellan.js?
