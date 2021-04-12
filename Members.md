# Members record
Parameter | type | optional | Description
----------|------|----------|----------  
bodygeeId | `int` | read-only | unique id of the member in the Bodygee system (read only)
clubId | `string` | required | unique id of the club in your company
memberId | `string` | required | unique id of the member in your company
firtsName | `string` | required | the first name / prename of the members 
lastName | `string` | required | the last name / surname of the member
gender | `enum` | optional | Gender of the member ['male, 'female', 'other']. Recommended because it's used to calculate body composition values.
dateOfBirth | `string` | optional | Date of birth with format of `YYYY-MM-DD`. Recommended because it's used to calculate body composition values.
email | `string` | optional | email address of the member. Recommended to enable access to Bodygee Client App.


# Get list of members
Get a list of all members of a club
## Request
Parameter | Values
----------|--------------------------  
**URL**|  `<BASE-URL-API>/club/{clubId}/members`  
**Method**| GET  
**Header**| `Authorization: Bearer <ACCESS-TOKEN>` 

### Success Responses
Response Code: `200 OK`
```
[
  {  
    "bodygeeId":"8929832"
    "clubId":"ABC"
    "memberId":"M039378"
    "firtsName":"Emma"
    "lastName":"Jenson"
    "gender":"female"
    "dateOfBirth":"1995-04-03"
    "email":"support@bodygee.com"
  },
  ...
]

```
### Error Responses
Response Code: `401 Unauthorized`  
=> `ACCESS-TOKEN` is missing or not valid anymore. Please request a new one.  

Response Code: `400 Bad Request`  
=> Please check error description
```
{
  "error": 9088,
  "Name": "ClubNotFound",
  "Details": "Club does not exist in the database"
}
```