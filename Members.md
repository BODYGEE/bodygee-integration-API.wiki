# Member record
Parameter | Type | Optional | Editable | Description
----------|------|----------|----------|------------  
bodygeeId | `string` | given | read-only | unique id of the member in the Bodygee system (read only)
clubId | `string` | required | add only | unique id of the club in your company (read only)
memberId | `string` | required | add only | unique id of the member in your company
firstName | `string` | required | editable  | the first name / prename of the members 
lastName | `string` | required | editable  | the last name / surname of the member
gender* | `enum` | optional* | editable  | gender of the member ['male, 'female', 'other']
dateOfBirth* | `string` | optional* | editable  | date of birth with format of `YYYY-MM-DD`
email** | `string` | optional** | editable | unique email address of the member in the Bodygee system 
size* | `int` | optional* | editable | Height of member [cm]. This will be automatically measured by 3d body scan.

\* _Required to calculate body composition values._  
** _Required to enable access to Bodygee Client App and/or 3D Viewer._  

***

# Get list of members
Get a list of all members of a club
## Request
Parameter | Values
----------|--------------------------  
**URL**|  `https://integration.service.bodygee.com/club/{clubId}/member`  
**Method**| GET  
**Header**| `Authorization: Bearer <ACCESS-TOKEN>` 

## Success Responses
`200 OK`
```
{
  "totalItems": 9,
  "page": 1,
  "totalPages": 1,
  "results": [
    {
      "bodygeeId":"8929832"
      "clubId":"ABC"
      "memberId":"M039378"
      "firstName":"Emma"
      "lastName":"Jenson"
      "gender":"female"
      "dateOfBirth":"1995-04-03"
      "email":"support@bodygee.com",
      "size":183
    },
    ...
  ]
}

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
## Paging
Add the parameters `page` and/or `pagesize` to the URL to get more results:  
`https://integration.service.bodygee.com/club/{clubId}/member?page=3`  
`https://integration.service.bodygee.com/club/{clubId}/member?page=1&pagesize=30`  

***

# Add new member
Add new member to a club.  

## Request
Parameter | Values
----------|--------------------------  
**URL**|  `https://integration.service.bodygee.com/club/{clubId}/member`  
**Method**| POST  
**Header**| `Authorization: Bearer <ACCESS-TOKEN>`  

## Request body
```
{  
  "clubId":"ABC",
  "memberId":"M039378",
  "firstName":"Emma",
  "lastName":"Jenson",
  "gender":"female",
  "dateOfBirth":"1995-04-03",
  "email":"support@bodygee.com",
  "sendMailOn1stScan": true
}
```

## Success Responses
`201 Created`
```
{  
  "bodygeeId":"8929832",
  "clubId":"ABC",
  "memberId":"M039378",
  "firstName":"Emma",
  "lastName":"Jenson",
  "gender":"female",
  "dateOfBirth":"1995-04-03",
  "email":"support@bodygee.com"
}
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

***

# Get a member
Get a member 
## Request
Parameter | Values
----------|--------------------------  
**URL**|  `https://integration.service.bodygee.com/club/{clubId}/member/{memberId}`  
**Method**| GET  
**Header**| `Authorization: Bearer <ACCESS-TOKEN>`  

## Success Responses
`200 Ok`
```
{  
  "bodygeeId":"8929832",
  "clubId":"ABC",
  "memberId":"M039378",
  "firstName":"Emma",
  "lastName":"Jenson",
  "gender":"female",
  "dateOfBirth":"1995-04-03",
  "email":"support@bodygee.com",
  "size":183
}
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

***

# Edit a member
Edit a member record.
## Request
Parameter | Values
----------|--------------------------  
**URL**|  `https://integration.service.bodygee.com/club/{clubId}/member/{memberId}`  
**Method**| POST  
**Header**| `Authorization: Bearer <ACCESS-TOKEN>`  

## Request body
```
{  
  "bodygeeId":"8929832",
  "clubId":"ABC",
  "memberId":"M039378",  
  "firstName":"Emma",
  "lastName":"Jenson",
  "gender":"female",
  "dateOfBirth":"1995-04-03",
}
```
## Success Responses
`200 Ok`
```
{  
  "bodygeeId":"8929832",
  "clubId":"ABC",
  "memberId":"M039378",
  "firstName":"Emma",
  "lastName":"Jenson",
  "gender":"female",
  "dateOfBirth":"1995-04-03",
  "email":"support@bodygee.com"
}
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

***

# Delete a member
Delete a member record.
## Request
Parameter | Values
----------|--------------------------  
**URL**|  `https://integration.service.bodygee.com/club/{clubId}/member/{memberId}`  
**Method**| DELETE  
**Header**| `Authorization: Bearer <ACCESS-TOKEN>`  

## Success Responses
`204 No Content`: Member successfully deleted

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