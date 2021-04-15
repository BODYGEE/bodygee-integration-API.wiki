# Request Access Token
request new access token by using <CLIENT_SECRET>  
## Request
Parameter | Values
----------|--------------------------  
**URL**|  `https://identity.service.bodygee.com/connect/token`  
**Method**| POST  
**Header** | `Content-Type: application/x-www-form-urlencoded`  
**Body**| `grant_type: client_credentials`  
.| `scope: bodygee-integrations`  
.| `client_id: <CLIENT-ID>`  
.| `client_secret: <CLIENT-SECRET>`  

## Success Responses
`200 OK`
```
{  
    "access_token": "ACCESS-TOKEN",  
    "expires_in": 3600,  
    "token_type": "Bearer"
}

```
## Error Responses
`400 Bad Request` => Please check the above listen body parameters
```
{  
    "error": "invalid_grant",  
    "error_description": "Invalid password"  
}  
```