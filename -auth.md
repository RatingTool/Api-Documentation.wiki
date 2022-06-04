# Getting Access

Most endpoints of the api require you to send a Bearer type api token inside the 'Authorization' header of your request.

This token is obtained by making a POST request to the /auth endpoint and supplying a discord oAuth2 authorization code for the RatingTool application like shown below.

```bash
curl -X POST https://api.ratingtool.xyz/auth?code=jlAzWyn8aa7M2iZYq3MfRZmPxRul2h -H "Content-Type: application/json" -H "Content-Length: 0" 
```

A response might look like this:

```json
{
    "access_token": "x9CFrvUbRAqb23TxLnDaAXUo6DKjwFAE.2579.376"
}
```

As you might be able to tell, every token is structured the same way. First, 32 characters (allowed characters are [a-z][A-Z][0-9], followed by a '.' and 4 numbers, followed by another '.' and and 3 numbers.

Every api token is valid until a new request is made to the /auth endpoint using a code that belongs to the same discord user. So, in case you ever lose your token, you can easily generate a new one!