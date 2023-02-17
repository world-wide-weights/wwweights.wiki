- Eventhandler and therefore projection is async => Update might be projected before create
- Unspecific tags that have a low count have to be ignored to increase performance
- Grouping requests to reduce db calls in frontend like related / statistics and items itself 
- Unfortunately with Generic Types in PaginatedResponse... Swagger can't display this properly so we just display this 
![image](https://user-images.githubusercontent.com/64607316/217602542-1407c7ae-8d75-4079-ade1-654f11d948af.png) and expect the onloocker to look into the item or Tag schema for more information
- Since we currently instantly approve Suggestions, we ignore the case that suggestions could overwrite each other if multiple are active at the same time, but one for example gets the votes a lot faster since its better, but later the "worse" suggestion gets its votes in and overwrites the better one. Technically this should be prevented by different people first approving different suggestions but later downvote the suggestion when it technically is worse than the updatedItem.
Also a case could be, that a suggestion suggests 2 good properties (1,2) and one bad (3).
Now a suggestion that improves property 3 gets approved, but later since 1 and 2 from the other suggestion are also better, the 3rd property gets worsened.
A solution to that would be splitting each suggestion in one suggestion per property. Eventstore stores one, but ReadDB gets it split, and approved will be handled separately, this would also enable, to show suggestions of multiple ppl on the same item if they suggested different properties.
- If we create a deleteEvent, its the last event on the item, but if the eventHandling fails for deleting it, we have the item in the ReadDb and potentially another error when trying to create an item on the same slug => Have error events stored logged so we can rerun them.
- We have to implement learnings from ItSecurity, where we have to think about the implications and likeliness of issues and if we can deal with "minor inaccuracy of data"
- In Microservices we get huge issues if something is handled in one service, and now sends information to another which is currently unavailable, it throws an error but it is not rlly handled.
=> Better logging to fix errors later, or ask if other service is available before handling stuff entirely