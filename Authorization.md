# Request Access Token
request new access token by using <CLIENT_SECRET>  
## Request
Parameter | Values
----------|--------------------------  
**URL**|  `<BASE-URL-ID>/connect/token`  
**Method**| POST  
**Header** | `Authorization: Basic <CLIENT-SECRET>`  
. | `Content-Type: application/x-www-form-urlencoded`  
**Body**| `grant_type: client_credentials`  
.| `scope: bodygee-integrations`  

### Success Responses
Response Code: `200 OK`
```
{  
    "access_token": "ACCESS-TOKEN",  
    "expires_in": 3600,  
    "token_type": "Bearer"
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
Please check the above listen body parameters.