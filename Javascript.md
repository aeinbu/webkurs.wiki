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
1. Install bower as a development dependency for node
```
npm install bower --g
```
2. Install require.js as a dependency for our webpages
```
bower init
bower install requirejs --save
```
3. Refactor the scripts and index.html to use require.js to register modules and load dependencies

### Exercise 3 - Use bower to retrieve an external library
1. Use Magellan.js to show formatted lattitude and longitude in Place's toString();
