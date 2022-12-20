### Genereller Aufbau 

```
/api/:kind/:version/:domainName/:commandName

Examples:
/api/query/v1/items/getList
/api/query/v1/tags/getList

/api/command/v1/item/submit
/api/command/v1/item/suggestChange
```

### API Design

Ist im Google Drive in einem Google Sheets




Query API Design

| **Route** | **Query** | **Response OK** |
| :-- | :-- | :-- |
| /api/query/v1/items/list | {<br/>  page?: number = 1 // Has to start with 1 not 0<br/>  limit?: number = 16<br/>  sort?: string = relevance (relevance, lightest, heaviest)<br/>  query?: string = "" // Search string e.g.: "Apple iPhone" in name and tags fields<br/>  tags?: string[] // Show only items with these tags included<br/>  slug?: string<br/>} | {<br/>  total: number<br/>  page: number<br/>  limit: number<br/>  data: Item[]<br/>} |
| /api/query/v1/items/related | {<br/>  page?: number = 1  // Has to start with 1 not 0<br/>  limit?: number = 16 // Count of items for related items<br/>  slug: string<br/>} | {<br/>  total: number<br/>  page: number<br/>  limit: number<br/>  data: Item[]<br/>} |
| /api/query/v1/items/statistics | {<br/>  query?: string = "" // Search string e.g.: "Apple iPhone" in name and tags fields<br/>  tags?: string[] // Show only items with these tags included<br/>} | {<br/>  heaviest: Item<br/>  lightest: Item<br/>  averageWeight: number // in Gramm<br/>} |
| /api/query/v1/tags/list | {<br/>  page?: number = 1 // Has to start with 1 not 0<br/>  limit?: number = 16<br/>  sort?: string = relevance (asc, desc, most-used)<br/>} | {<br/>  total: number<br/>  page: number<br/>  limit: number<br/>  data: Tag[]<br/>} |
| /api/query/v1/tags/related | {<br/>  page?: number = 1 // Has to start with 1 not 0<br/>  limit?: number = 16<br/>  query?: string = "" // Search string e.g.: "Apple iPhone" in name and tags fields<br/>  tags?: string[] // Show only items with these tags included<br/>} | {
<br/>  total: number
<br/>  page: number
<br/>  limit: number
<br/>  data: Tag[]
<br/>} |




Command API Design

| **Route** | **Body** | **Response OK** |
| :-- | :-- | :-- |
| /api/command/v1/items/insert | {<br/>  name: string<br/>  weight: {<br/>    value: number<br/>    aditionalValue?: number<br/>    isCa?: number<br/>  }<br/>  source?: string<br/>  image?: string // URL to image<br/>  tags?: string[]<br/>} |   |
| /api/command/v1/items/suggest | {<br/>  name?: string<br/>  weight: {<br/>    value?: number<br/>    aditionalValue?: number<br/>    isCa?: number<br/>  }<br/>  source?: string<br/>  image?: string // URL to image<br/>  tags?: string[]<br/>} |   |




Entities

|   |   |
| :--: | :--: |
| Item | {<br/>    "id": "0ab3fd6f-aa90-4b1f-a6b3-fdd17a3a3947",<br/>    "name": "Tesla Model 3",<br/>    "slug": "tesla-model-3",<br/>    "weight": {<br/>        "value": 1825,<br/>        "aditionalValue": 2000, /** Optional */<br/>        "isCa": false<br/>        /* In Gramm and 1e10 */<br/>    },<br/>    "source": "https://wikipedia.org/wiki/Tesla_Model_3", /** Optional */<br/>    "image": "https://via.placeholder.com/350x150", /** URL to image Optional */<br/>    "tags": [{ // Other Issue<br/>        "name":"Tesla Model 3",<br/>        "slug":"tesla-model-3",<br/>        "count": 345<br/>    }],<br/>    "user": "arnorld doofenschmirtz"<br/>} |
| Tag | {<br/>  "name":"Tesla Model 3",<br/>  "slug":"tesla-model-3",<br/>  "count": 345<br/>} |