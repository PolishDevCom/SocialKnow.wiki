# API Documentation

## Table of Contents

1. [Overview](#overview)
   * [Authorization](#authorization)
   * [Localization](#localization)
2. [Articles](articles)
3. [Discussions](discussions)
4. [Events](events)
5. [Photos](photos)
6. [Posts](posts)
7. [Profiles](profiles)
8. [User](user)

## Overview
API in current state has 7 endpoints:
* Articles
* Discussions
* Events
* Photos
* Posts
* Profiles
* User

API will always respond in JSON format.
Arguments to endpoints are also in JSON format.

### Authorization
Authorization is performed using the JWT token.
For all API calls where authorization is needed headers are expected as:
* `Authorization: Bearer <JWT_TOKEN>`

### Localization
To select the appropriate localization, the culture type should be placed in the request URI in the `{culture}` part of the URI.

Currently there are two cultures implemented:
* en-US - errors and messages in English i.e. `en-US/api/Articles`
* pl-PL - errors and messages in Polish i.e. `pl-PL/api/Events/subscribe`

[articles]: https://github.com/UgzSourceCode/SocialKnow/wiki/Articles
[discussions]: https://github.com/UgzSourceCode/SocialKnow/wiki/Discussions
[events]: https://github.com/UgzSourceCode/SocialKnow/wiki/Events
[photos]: https://github.com/UgzSourceCode/SocialKnow/wiki/Photos
[posts]: https://github.com/UgzSourceCode/SocialKnow/wiki/Posts
[profiles]: https://github.com/UgzSourceCode/SocialKnow/wiki/Profiles
[user]: https://github.com/UgzSourceCode/SocialKnow/wiki/User