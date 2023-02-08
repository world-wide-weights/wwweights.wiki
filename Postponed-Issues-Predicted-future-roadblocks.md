- Eventhandler and therefore projection is async => Update might be projected before create
- Unspecific tags that have a low count have to be ignored to increase performance
- Grouping requests to reduce db calls in frontend like related / statistics and items itself 
- Unfortunately with Generic Types in PaginatedResponse... Swagger can't display this properly so we just display this 
![image](https://user-images.githubusercontent.com/64607316/217602542-1407c7ae-8d75-4079-ade1-654f11d948af.png) and expect the onloocker to look into the item or Tag schema for more information