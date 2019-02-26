Getting started with the CrossLead API consists of the following steps:

1. [Create a CrossLead App](#create-a-crosslead-app)
2. [Authorize using OAuth 2.0](#authorize-using-oauth-20)
3. [Call API Methods](#call-api-methods)

# Create a CrossLead App
While logged into CrossLead Platform, go to `https://{your-deployment}.crosslead.com/applications`. If you **don't** see this option, ask your administrator or contact support@crosslead.com to grant you the following permissions on your organization:
> Feature: `Admin Applications`

> Permission: `Edit Application Client`

You should see a page like the following screenshot:

![image](https://cloud.githubusercontent.com/assets/7517088/25951270/27f8572a-362b-11e7-8bc1-03b7120b5abe.png)

Click on `Add Integration`, choose a name for your app, and click save. A row should appear with your new app. Record the the `Client ID` and `Client Secret` values - you'll need those for the next step.

# Authorize using OAuth 2.0
The CrossLead API uses token-based authentication via the [OAuth 2.0 protocol](https://oauth.net/2/). Specifically, we use the [authorization code grant flow](https://tools.ietf.org/html/rfc6749#section-4.1). Here is a visualization of the flow, courtesy of [Slack](https://api.slack.com/docs/oauth):

![image](https://fst.slack-edge.com/bfaba/img/api/slack_oauth_flow_diagram@2x.png)

Authorize your users (or a service account) with the following steps:

## 1. Obtain an authorization code
- Click the "Generate Authorization Code" button <img src="https://image.flaticon.com/icons/png/128/25/25185.png" width="20" height="20" align="top"> for your app
- Select the permissions (`scopes`) you would like to request
- Obtain an authorization code
  - If you'd like to authorize **yourself or a service account**, simply click "Get Code" and proceed to [step 2](#access-token) below.
  - If you'd like **your users** to authorize themselves, you'll need to implement the following steps of the authorization code grant flow:
    - Send your users to an authorization URL. For instance, you could place an "Install CrossLead" link or button on your own site.
    - To create the authorization URL, you'll need to implement a redirect for further processing. For example, you could create the page `http://www.example.com/crosslead-integration`.
    - Enter this redirect URL in the modal. The system will generate both an authorization URL as well as code for a sample button.
    - This URL will ask your users to grant access to their CrossLead Platform data to your app.
    - Once your user confirms, they will be redirected to the custom URL that you specified. This URL will receive the user's authorization code in a `?code` querystring parameter. Using the previous example, your server would receive the following request: `http://www.example.com/crosslead-integration?code=<GENERATED_ACCESS_CODE>`
    - You should use the authorization code to obtain an access token ([step 2](#access-token) below).

## <a id="access-token" />2. Exchange the authorization code for an access token
Your integration will need to exchange the authorization code for an access token to make requests. In order to do this, your integration should make a `POST` request from your server as follows:

```
POST /oauth2/token HTTP/1.1
Host: <Your CrossLead Platform URL, e.g. platform.crosslead.com>
Content-Type: application/json
Authorization: Basic <HTTP_BASIC_AUTH_HEADER>
Cache-Control: no-cache

{
	"code": "<YOUR_ACCESS_CODE_HERE>",
	"grant_type": "authorization_code",
	"redirect_uri": "<YOUR_REDIRECT_HERE>"
}
```

Where `HTTP_BASIC_AUTH_HEADER` is [an http-basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication) formatted header containing your Client ID (as the username) and Client Secret (as the password) values.

For example, if you are developing in NodeJS, you could do the following:
```js
// Replace with your client id
var clientId = '5902c212874fe43c433b134a';

// Replace with your client secret
var clientSecret = '963095c8-4f14-4dd8-bf25-0ed16890f223';

var buff = new Buffer(clientId + ':' + clientSecret);

// encode the string in base64
var header = 'Authorization: Basic ' + buff.toString('base64');
```
**Alternatively**, you can use an OAuth client library to construct and send the access token request for you. You can find a sample listing of open-source libraries at: https://oauth.net/code/#client-libraries

If all goes well, you should receive the following response:

```json
{"access_token":"<ACCESS_TOKEN>","token_type":"Bearer"}
```

# Call API Methods
Finally, you can use the `ACCESS_TOKEN` to make authenticated requests to the CrossLead API. Pass the token in an `Authorization` header in the following format:
```
Authorization: Bearer <ACCESS_TOKEN>
```

For example, you can issue the following request to our test endpoint to confirm connectivity:
```
GET /v2/test HTTP/1.1
Host: platform.crosslead.com
Authorization: Bearer <ACCESS_TOKEN>
Cache-Control: no-cache
```

Note that the base URL for all endpoints is `<your CrossLead Platform URL>/v2/`, e.g. `https://platform.crosslead.com/v2/` in the above example. 

## API Documentation
You can view full API documentation by opening the API base URL (e.g. https://platform.crosslead.com/v2/) directly in your browser, as well as try out the API using our test browser client.

## Client SDKs
_Coming soon_

## Code Samples
_Coming soon_