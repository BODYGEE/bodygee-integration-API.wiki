# Get Coach App Link
Get predefined link to access member's result in the Bodygee Coach App.  
The coach has to be sign-in to Coach App in advance.  
## Request
Parameter | Values
----------|--------------------------  
**URL**|  `https://integration.service.bodygee.com/club/{clubId}/member/{memberId}/token/coach-app`  
**Method**| GET  
**Header**| `Authorization: Bearer <ACCESS-TOKEN>` 

## Success Responses
`200 OK`
```
{  
  "clubId":"ABC",
  "memberId":"M039378",
  "link":"https://app.bodygee.com/en/client/135989/dashboard",
  "expires":"2021-07-03T08:45:23Z"
}
```
## Error Responses
`401 Unauthorized` => `ACCESS-TOKEN` is missing or not valid anymore. Please request a new one.  

`400 Bad Request` => Please check error description
```
{
  "error": NNN,
  "Name": "Name of the error",
  "Details": "Detailed description of the error"
}
```

***

# Get Client App Token
Redirect your members to Bodygee Client App.  
Member i s automatically signed in to Bodygee Client.  
## Request
Parameter | Values
----------|--------------------------  
**URL**|  `https://integration.service.bodygee.com/club/{clubId}/member/{memberId}/token/client-app`  
**Method**| GET  
**Header**| `Authorization: Bearer <ACCESS-TOKEN>` 

## Success Responses
`200 OK`
```
{  
  "clubId":"ABC",
  "memberId":"M039378",
  "link":"bodygee://app/client.bodygee.com?token=XYZ",
  "expires":"2021-07-03T08:45:23Z"
}
```
## Error Responses
`401 Unauthorized` => `ACCESS-TOKEN` is missing or not valid anymore. Please request a new one.  

`400 Bad Request` => Please check error description
```
{
  "error": NNN,
  "Name": "Name of the error",
  "Details": "Detailed description of the error"
}
```