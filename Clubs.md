# Get list of clubs
Get a list of the available clubs.  
## Request
Parameter | Values
----------|--------------------------  
**URL**|  `<BASE-URL-API>/clubs`  
**Method**| GET  
**Header**| `Authorization: Bearer <ACCESS-TOKEN>` 

### Success Responses
Response Code: `200 OK`
```
[
  {  
    "id": 1092,  
    "clubId": "AAA",  
    "clubName": "Name of the club",
  },
  ...
]

```
### Error Responses
Response Code: `401 Unauthorized`  
=> `ACCESS-TOKEN` is missing or not valid anymore. Please request a new one.  