# Request Access Token
request new access token by using <CLIENT_SECRET>  
## Request
Parameter | Values
----------|--------------------------  
**URL**|  `<BASE-URL-ID>/connect/token`  
**Method**| POST  
**Header**| `Content-Type: application/x-www-form-urlencoded`  
. | `Authorization: Basic <CLIENT-SECRET>`  
**Body**| `grant_type: client_credentials`  
.| `scope: bodygee-integrations offline_access`  

### Success Responses
Response Code: `200 OK`
```
{  
    "access_token": "ACCESS-TOKEN",  
    "expires_in": 3600,  
    "token_type": "Bearer",  
    "refresh_token": "REFRESH-TOKEN"  
}

```
### Error Responses
Response Code: `400 Bad Request`  
```
{  
    "error": "invalid_grant",  
    "error_description": "Invalid password"  
}  
```