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
`400 Bad Request`, `404 Not Found` or `422 Unprocessable Entity` => Please check response object
```
{
  "error": NNN,
  "Name": "Name of the error",
  "Details": "Detailed description of the error"
}
```

***

# Get Client App Token
If members are added including an email address, then an account for the Bodygee Client App has been automatically created.  
With this token, your members are redirected to the Bodygee Client App and automatically signed in.  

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
  "link":"https://client.bodygee.com/app?token=XYZ",
  "linkAlternative":"bodygee://app/client.bodygee.com?token=XYZ",
  "expires":"2021-07-03T08:45:23Z"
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
## How to use
Within your mobile app call the `link` you receive from the API. Android and iOS automatically redirect to the Bodygee Client App if the app is installed.

If the call fails redirect to the app store:   
On iOS: `https://apps.apple.com/ch/app/bodygee/id1167474567`  
On Android: `https://play.google.com/store/apps/details?id=com.bodygee.clientapp`  
Fallback: `https://client.bodygee.com/`  
  
  
***  
  
# Get 3D Viewer Token
If members are added including an email address, then an account for the Bodygee 3D Viewer has been automatically created.  
With this link, your members are redirected to the Bodygee 3D Viewer and automatically signed in.  

## Request
Parameter | Values
----------|--------------------------  
**URL**|  `https://integration.service.bodygee.com/club/{clubId}/member/{memberId}/token/client-3dviewer`  
**Method**| GET  
**Header**| `Authorization: Bearer <ACCESS-TOKEN>` 

## Success Responses
`200 OK`
```
{  
  "clubId":"ABC",
  "memberId":"M039378",
  "link":"https://view.bodygee.com/login/token=XYZ",
  "expires":"2021-07-03T08:45:23Z"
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