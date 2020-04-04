_Alpha version, before Swagger_

All API has base URL **_/api_**

Method | URL | RequestBody | Response | Comment
--- | --- | --- | --- | ---
**Auth** 
POST | /login
POST | /logout
**OrderRequest**
GET | /requests?search='' | | | Search Requests ( by item name, by location, by beneficiary name, by organization name). Alternative GET /search?q=''
POST | /requests | _See create request_

### Authentication method
TBD

### Create request object
```javascript
{
   "beneficiary": {
      name: string,
      adress: string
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