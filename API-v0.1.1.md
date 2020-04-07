_Alpha version, before Swagger_

All API has base URL **_/api_**

Method | URL | RequestBody | Response | Comment
--- | --- | --- | --- | ---
**Auth** 
POST | /login
POST | /logout
**OrderRequest**
GET | /requests | - | _See Requests search_ | get requests of organization
GET | /items?search= | _See Items search_ | Search Requests ( by item name, by location, by beneficiary name, by organization name, by creator). Alternative GET /search?q=''
POST | /requests | _See create request_
PUT  | /requests/{id} | | | Update request
DELETE  | /requests/{id} | | | Delete request
GET | /items?search= | _See Items search_ | Search Items ( by item name, by location, by beneficiary name, by organization name). Alternative GET /search?q=''
GET | /benificiaries?search= | - |  | search for beneficiary by region county and postal code

### Authentication method
TBD

### RequestsItems search
```javascript
{
   items: [{
      "id": number,
      "name": string,
      "quantity": number,
      "address": string, //built form beneficiary address
   }]
}
```

### Create request item
```javascript
{
   "beneficiaryId": number,
   "items": [{
      "name": string,
      "quantity": number,
   }],
   "deadline": timestamp
}
```

### Get all requests of user's organization
```javascript
[
{
   "beneficiaryName": string,
   "creatorName": string,
   "createdAt: timestamp,
   "deadline": timestamp
}
]
```

TBD:
search response pagination
contact person of request is defferent from current user
partial coverage of request
price of items