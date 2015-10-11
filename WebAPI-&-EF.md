## WebAPI & EF
### Exercise 1
1. Create the data model classes (EF code first)
   - Entities:
     - Place (abstract)
     - Home (inherits Place)
     - Business (inherits Place)
     - Shop (inherits Place)
2. Create the DbContext subclass and expose the Places table
3. Use EF migrations framework to setup the database
   - When we don't specify the connection string, the following defaults are used:
     - server: (localdb)
     - database: _our-namespace_._our-dbcontext-subclass_

### Exercise 2
1. Create the Place WebAPI controller
   - Methods:
     - get all places (only key data)
     - get place by id (all data)
     - add place
     - delete
     - ??? edit
2. Test in browser by navigating to `/api/places`
3. Bonus: test adding a Place with fiddler
   - Insert a row in the database by issuing a POST request to `/api/places` with `Content-Type: application/json` and the following payload:
```
{
    "$type": "OneCircleWeb.DAL.Home, 1CircleWeb",
    lattitude: 59.917290,
    longitude: 10.727012,
    title: "Slottet",
    whoLivesHere: "Harald and Sonja"
}
```
