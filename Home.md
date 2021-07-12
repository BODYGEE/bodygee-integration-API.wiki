## General definitions
Placeholder | description | value
------------|-------------|--------
`BASE-URL-ID` | base URL to create your access_token | https://identity.service.bodygee.com  
`BASE-URL-API` | base URL of all API endpoints | https://integration.service.bodygee.com    
`CLIENT-ID` | your company specific id |   
`CLIENT-SECRET` | your company specific secret key |   

## Authentication
The API is protected using JWT Bearer Authentication. You need to request an `access_token` before you can call the API.  
* [Request Access Token](https://github.com/BODYGEE/bodygee-integration-API/wiki/Authorization): `POST <BASE-URL-ID>/connect/token`  

## Clubs
A club is a location within your entire company and created by Bodygee.
* [Get list of clubs](https://github.com/BODYGEE/bodygee-integration-API/wiki/Clubs): `GET <BASE-URL-API>/club` 

## Members
A member is your client / visitor of your club
* [Get list of members](https://github.com/BODYGEE/bodygee-integration-API/wiki/Members#get-list-of-members): `GET <BASE-URL-API>/club/{clubId}/member`  
* [Add new member](https://github.com/BODYGEE/bodygee-integration-API/wiki/Members#add-new-member): `POST <BASE-URL-API>/club/{clubId}/member`  
* [Get a member](https://github.com/BODYGEE/bodygee-integration-API/wiki/Members#get-a-member): `GET <BASE-URL-API>/club/{clubId}/member/{memberId}`  
* [Edit a member](https://github.com/BODYGEE/bodygee-integration-API/wiki/Members#edit-a-member): `POST <BASE-URL-API>/club/{clubId}/member/{memberId}`  
* [Delete a member](https://github.com/BODYGEE/bodygee-integration-API/wiki/Members#delete-a-member): `DELETE <BASE-URL-API>/club/{clubId}/member/{memberId}`  

## Member Tokens
Predefined redirect links for each member and temporary tokens
* [Get Coach App Link](https://github.com/BODYGEE/bodygee-integration-API/wiki/Members-Tokens-and-logins#get-coach-app-link): `GET <BASE-URL-API>/club/{clubId}/member/{memberId}/token/coach-app`  
* [Get Client App Token](https://github.com/BODYGEE/bodygee-integration-API/wiki/Members-Tokens-and-logins#get-client-app-token): `GET <BASE-URL-API>/club/{clubId}/member/{memberId}/token/client-app`  