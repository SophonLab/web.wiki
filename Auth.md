At sophon we use [Auth0](https://auth0.com/) as our identity provider.
Below is a graph showing a typical authentication workflow.

![Authentication Workflow](https://ibb.co/fyWGxn)

## Authentication at Frontend

At frontend if we detected that current session has no user identity, the header will show a "Sign In / Register" link. Once click on that link, user will be redirected to sophon.auth0.com for identification, and once identify verified user will be redirected back to the frontend website, with "access_token" as the URL query parameter, which will then be persisted into localStorage.

For Authentication refresh, we uses Silent Authentication whenever we received a 403 as API call response.

A global fetch is implement in frontend to handle those user authentication / token refresh, the logic can be demonstrated by the following pseudo code (a little bit complicated since we have some back-and-forth between our web page and auth0 authorize page):

```
// fetch is a function we used to get API resources
function fetch(url, options) {
  response = originFetch(url, options) // originFetch is provided by browser
  if response.status == 401
    // API returns 401, unauthorized
    refreshAccessToken()
  else
    return response
  end
}

// called by fetch
function refreshAccessToken() {
  // redirect to auth0 authorize page with 'prompt=none', silent authentication
  // state will be sent to there which will be restored later
  redirect(
    'https://sophon.auth0.com/authorize?' +
    'state=' + application.toState() // serialize application state as a string
  )
}

// restore state, happens when authentication at auth0 has finished 
// and user is redirected back to our website 
// with query parameter state=what we provide above in refresh access token 
function restoreState() {
  state = getStateFromUrl()
  restoreApplicationWithState(state)
  // since last fetch was failed due to expired access token
  // given new token we want to trigger the exact same user behavior again
  if state.pendingFetch
    // we will always record last action (object express user intention)
    // apply it just as a button is clicked by the user
    applyAction(state.lastAction)
  end
}
```

## Authentication at Backend

We will have an authorizer deployed at AWS Api Gateway which verifies the access token from user HTTP requests. If the token is missing or not valid, HTTP 403 will be returned.

If the token is valid, the following information will be carried on to upstream API endpoints:

```
sub    : 'user_id', // used as user id in our system
email  : 'user@user.com',
name   : 'User 1',
picture: 'https://my.profile/user1.png'
```

### Lambda Endpoints

Authorization context can be retrieved via event.requestContext.authorizer.

```
module.exports.myLambdaFunction = (event, context, callback) => {
  if (event.requestContext && event.requestContext.authorizer) {
    const userId = event.requestContext.authorizer.sub;
    const userEmail = event.requestContext.authorizer.email;
    const userName = event.requestContext.authorizer.name;
    const userPicture = event.requestContext.authorizer.picture;
  }
};
```

### HTTP Endpoints

Headers will be appended to API request headers (if we manually did the mapping in API gateway console). As a convention let's always name them as something such as 'SOPHON-USER-ID'.


![Gateway HTTP endpoint configuration](https://ibb.co/cHWc3S)

A sample header from Cloud watch logs

```
Endpoint request headers: {
  CloudFront-Viewer-Country=US, 
  CloudFront-Forwarded-Proto=https, 
  origin=http://localhost:3000, 
  Accept-Encoding=gzip, 
  deflate, 
  br, 
  SOPHON-USER-ID=facebook|10213030532549496, 
  Authorization=*********************************UVs7Rd, 
  SOPHON-USER-NAME=Zhenhua Cao, 
  X-Amz-Cf-Id=xm6-N0UFAy4WLcuzvup5NpzGVqj77sixkA4xvF9vMdF2YF1W2vQdHA==, 
  content-type=multipart/form-data; 
  boundary=----WebKitFormBoundaryWPASFYDyYYkYEizy, 
  SOPHON-USER-EMAIL=ben@bencao.it, 
  CloudFront-Is-Desktop-Viewer=true, 
  x-amzn-apigateway-api-id=ur2mz26vge, 
  Accept=*/*, 
  alexatoolbar-alx_ns_ph=AlexaToolbar/alx-4.0, 
  CloudFront-Is-Mobile-Viewer=false, 
  Referer=http://localhost:3000/build, 
  X-Forwarded-Proto=https, 
  CloudFront-Is-SmartTV-Viewer=false, 
  dnt=1, 
  X-Forwarded-Port=443, 
  X-Amzn-Trace-Id=Root=1-5a838183-80bde2c086c7aac3e7fee22e, 
  Via=2.0 268e93bbea8973f6b97c5a37790d...
}
```

## References

[Implicit Grant Workflow](https://auth0.com/docs/api-auth/grant/implicit)