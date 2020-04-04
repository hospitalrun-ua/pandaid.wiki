_Alpha version, before Swagger_

All API has base URL _/api_

Method | URL | RequestBody | Response | Comment
--- | --- | --- | --- | ---
**Auth** 
POST | /login
POST | /logout
**OrderRequest**
GET | /requests?search='' | | | Search Requests ( by item name, by location, by beneficiary name, by organization name). Alternative GET /search?q=''
POST | /requests
