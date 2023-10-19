We're excited to introduce you to the Fithub API, a gateway to seamlessly integrate the cutting-edge wellness experience of Fithub into your own applications. With the power of state-of-the-art GenAI technology, Fithub delivers hyper-personalized wellness content, and now you can bring this experience directly to your users through our APIs.

# Quickstart

This documentation will provide you with all the essential information you need to get started, from understanding the API endpoints to making successful requests and handling responses.

## Step 1: Setting up your API key

We'll provide you with a unique api key and api secret. You'll need these credentials to authenticate users and integrate the Fithub experience within your app[^1].

<b>Note:</b> Make sure to not share the credentials with anyone! The API key and secret should remain private.

[^1]: <b>Nugget:</b> Provide us with your company logo for your users to enjoy a custom branded experience.

## Step 2: Authenticate User Credentials

Before accessing the fithub app api, it is necessary for your users to be authenticated. Send an authentication request to the following endpoint using the library of your choice or the terminal:

`https://us-central1-chat-6f260.cloudfunctions.net/corporateApiAuthentication`

This is a POST API that accepts 4 arguments in its body (and 2 optional fields):

```javascript
{
    "name": string, // user name
    "email": string, // unique user email
    "api_key": string, // provided credential
    "api_secret": string, // provided credential
    "sub_organization_id": string, // (optional) segment group of users by unique ids
    "sub_organization_name": string, // (optional) segment names
}
```

Example usage for the above API:

`curl -H 'Content-Type: application/json' -X POST -d '{"data": { "name": "", "email": "", "api_key": "", "api_secret": "" }}' 'https://us-central1-chat-6f260.cloudfunctions.net/corporateApiAuthentication'`

The returned object from the endpoint is a json blob with the following data structure:

```javascript
{
    "token": string | null,
    "success": boolean,
    "status": number {
	200: "successfully signed in user",
	400: "missing credentials in query",
	410: "invalid credentials in query",
	500: "internal server error",
	510: "error creating user account in fit hub"
    },
    "error": string | null
}
```

Parse and retrieve the token from the response body. The received token is a standard JWT token that'll be used to securely access all Fithub API endpoints. This token remains valid for 1 hour after which it needs to be generated again for each subsequent API access.

## Step 3: Access the Fithub experience

After authenticating user credentials and receiving the token, Fithub app experience can be accessed from within your app using the endpoint:

`https://chat-6f260.web.app/corporation?token=<received token from authentication api>`

Integrate the endpoint as an iframe, webview or redirect your users to the web for a truly transformative wellness experience.
