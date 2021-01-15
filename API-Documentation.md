# API Documentation

## Table of Contents

1. [Overview](#overview)
   * [Authorization](#authorization)
   * [Localization](#localization)
2. [Articles](#articles)
3. [Discussions](#discussions)
4. [Events](#events)
5. [Photos](#photos)
6. [Posts](#posts)
7. [Profiles](#profiles)
8. [User](#user)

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
Currently there are two cultures implemented:
* en-US - errors and messages in english,
* pl-PL - errors and messages in polish

To select the appropriate language, it should be placed in the query url in the {culture} part.

[articles]: https://github.com/UgzSourceCode/SocialKnow/wiki/Articles
[discussions]: https://github.com/UgzSourceCode/SocialKnow/wiki/Discussions
[events]: https://github.com/UgzSourceCode/SocialKnow/wiki/Events
[photos]: https://github.com/UgzSourceCode/SocialKnow/wiki/Photos
[posts]: https://github.com/UgzSourceCode/SocialKnow/wiki/Posts
[profiles]: https://github.com/UgzSourceCode/SocialKnow/wiki/Profiles
[user]: https://github.com/UgzSourceCode/SocialKnow/wiki/User