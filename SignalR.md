## SignalR
## DEMO or EXERCISE???: Realtime comments feed with SignalR
1. Add data model for the Comment entity
   - Properties:
     - foreign key to Place (and make corresponding other end of relation)
     - author
     - the comment text
   - Add to the DbContext subclass: DbSet<Comment>
2. Use migrations framework to update the database
   - add-migration
   - update-database
3. Add the content SignalR hub
   - Methods:
     - add
     - list by location-id (if webAPI: setup this route with attribute routing)
2. Test in browser by navigating to ...???


```
var reviews = $.connection.reviewsHub;

reviews.client.reviewAdded = function(data) {
    console.log(data);
};

$.connection.hub.start().done(function() {
    reviews.server.addReview({
        Id: 1,
        Author: "Arjan",
        Text: "Kult sted!",
        PlaceId: 2
    });
});
```
