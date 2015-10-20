# Javascript
## Exercise 1 - Types
### Create a type for Place

|Type Name|Properties|
|---------|----------|
|Place    |title, latitude and longitude|

   - Override the toString method
   - Create a Location, write it to the console and test in node.js

### Create types for Home, Sight, Shop. (They should be subtypes of Place)

|Type Name|Additional Properties|
|---------|----------|
|Home     |whoLivesHere|
|Business | |
|Shop     |whatDoTheySell, openHours|

- Create one of each type, write them to the console and test in node.js

## Exercise 2 - Modules and loaders
### Install bower
- Install bower globally on your computer
```
npm install bower -g
```
### Install require.js as a dependency in our project
```
bower init
bower install requirejs --save
```
- Refactor the scripts and index.html to use require.js to register modules and load dependencies

### Exercise 3 - Use bower to retrieve an external library, and load it as a dependency
- Use Magellan.js to show formatted latitude and longitude in Place's toString();
```
bower install magellan-coords --save
```
Documentation for magellan.js can be found here: http://dbarbalato.github.io/magellan/