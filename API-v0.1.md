_Alpha version, before Swagger_

All API has base URL **_/api_**

Method | URL | RequestBody | Response | Comment
--- | --- | --- | --- | ---
**Auth** 
POST | /login
POST | /logout
**OrderRequest**
GET | /requests?search='' | - | _See Requests search_ | Search Requests ( by item name, by location, by beneficiary name, by organization name). Alternative GET /search?q=''
POST | /requests | _See create request_
PUT  | /requests/{id} | | | Update item
PUT | /requests/{is}/status | | | Update item status
GET | /items?search=

### Authentication method
TBD

### RequestsItems search
Do we want pagination?
```javascript
{
   items: [{
      "id": number,
      "name": string,
      "quantity": number,
      "quantityCovered": number,
      "price"?: number,
      "state": RequestStateEnum,
      "beneficiary"?: {}
      "contactPerson": {}
   }]
}
```

### Create request items
```javascript
{
   "beneficiary": {
      name: string,
      address: string
   },
   "contactPerson"?: { //optional(if different from current user)
      name: string, //Ivan Ivanox - контактна особа з організаціі 
      email?: email,
      phone?: phone,
      website?: 
   },
   "items": [{
      "name": string,
      "quantity": number,
      "price"?: number
   }],
   "deadline": timestamp
}
```