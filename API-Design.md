### Genereller Aufbau 

```
/api/:kind/:version/:domainName:/:commandName

Examples:
/api/query/v1/items/getList
/api/query/v1/tags/getList

/api/command/v1/item/submit
/api/command/v1/item/suggestChange
```

### API Design
#### Get one item with detailed view
```
/api/query/v1/items/getOne

Query: 
{
   slug: string // required
}

---
Returns Item
```