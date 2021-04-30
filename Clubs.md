# Club record
Parameter | Type | Optional / Editable | Description
----------|------|-----------------|------------  
bodygeeId | `int` | read-only | unique id of the club in the Bodygee system
clubId | `string` | required, read-only | unique id of the club in your company
clubName | `string` | required, editable  | informational name of the club

\* _Required to calculate body composition values._  
** _Required to enable access to Bodygee Client App._  

***

# Get list of clubs
Get a list of the available clubs.  
## Request
Parameter | Values
----------|--------------------------  
**URL**|  `https://integration.service.bodygee.com/club`  
**Method**| GET  
**Header**| `Authorization: Bearer <ACCESS-TOKEN>` 

## Success Responses
`200 OK`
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
## Error Responses
`401 Unauthorized` => `ACCESS-TOKEN` is missing or not valid anymore. Please request a new one.  
`400 Bad Request`, `404 Not Found` or `422 Unprocessable Entity` => Please check response object
```
{
  "error": NNN,
  "Name": "Name of the error",
  "Details": "Detailed description of the error"
}
```