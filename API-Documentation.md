# API Documentation

## Table of Contents

1. [Overview](#overview)
   * [Authorization](#authorization)
   * [Localization](#localization)
2. [Articles](#articles)
   * [List of articles](#list-of-articles)
   * [Details of article](#authorization)
   * [Create article](#create-article)
   * [Edit article](#edit-article)
   * [Delete article](#delete-article)
3. [Discussions](#discussions)
   * [List of discussions](#list-of-discussions)
   * [Details of discussion with list of posts](#details-of-discussion-with-list-of-posts)
   * [Create discussion](#create-discussion)
   * [Edit discussion](#edit-discussion)
   * [Delete discussion](#delete-discussion)
   * [Close discussion](#close-discussion)
   * [Open discussion](#open-discussion)
   * [Pin discussion](#pin-discussion)
   * [Unpin discussion](#unpin-discussion)
4. [Events](#events)
   * [List of events](#list-of-events)
   * [Details of event](#details-of-event)
   * [Create new event](#create-new-event)
   * [Edit event](#edit-event)
   * [Delete event](#delete-event)
   * [Subscribe event](#subscribe-event)
   * [Unsubscribe event](#unsubscribe-event)
5. [Photos](#photos)
   * [Add photo](#add-photo)
   * [Delete photo](#delete-photo)
   * [Set photo main](#set-photo-main)
6. [Posts](#posts)
   * [Create new post](#create-new-post)
   * [Delete post](#delete-post)
   * [Edit post](#edit-post)
   * [Pin post](#pin-post)
   * [Unpin post](#unpin-post)
7. [Profiles](#profiles)
   * [Get profile](#get-profile)
8. [User](#user)
   * [Get current user](#get-current-user)
   * [Delete user](#delete-user)
   * [Register new user](#register-new-user)
   * [Log in user](#log-in-user)
   * [Add new role to user](#add-new-role-to-user)
   * [Delete role from user](#delete-role-from-user)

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

## Articles
Endpoint for handling articles.

### List of articles
| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| List| GET    | /{culture}/api/Articles              | Fetches lists of articles with selected pagination filter.|

Call to this API method will retrive a list of articles.
Response is paginated:
* its default page size is 10 and cannot be higher than 25
* default page number is 1 and cannot be lower than 1
These can be changed in request.

User can parametrize request:
* PageNumber (default: 1) - will returns chosen page number, i.e. `en-US/api/Articles?PageNumber=2`
* PageSize (default: 10) - will set size of page of response, i.e. `en-US/api/Articles?PageSize=4`

Response data will be in the following format:
```
{
  "data": [
    {
      "id": <guid>,
      "title": <string>,
      "image": <string>,
      "abstract": <string>",
      "content": <string>,
      "createdBy": <string>,
      "created": "2021-01-11T09:48:15.533Z"
    }
  ],
  "succeeded": <bool>,
  "errors": [
    <string>
  ],
  "message": <string>,
  "pageNumber": <int>,
  "pageSize": <int>,
  "firstPage": <string>,
  "lastPage": <string>,
  "totalPages": <int>,
  "totalRecords": <int>,
  "nextPage": <string>,
  "previousPage": <string>
}
```
Example response for `en-US/api/Articles?PageNumber=1&PageSize=2`:
```json
{
  "pageNumber": 1,
  "pageSize": 2,
  "firstPage": "https://localhost:44324/en-US/api/Articles?pageNumber=1&pageSize=2",
  "lastPage": "https://localhost:44324/en-US/api/Articles?pageNumber=2&pageSize=2",
  "totalPages": 2,
  "totalRecords": 3,
  "nextPage": "https://localhost:44324/en-US/api/Articles?pageNumber=2&pageSize=2",
  "previousPage": null,
  "data": [
    {
      "id": "4057c24c-8afb-4f3f-9de9-c15b1d37fd3e",
      "title": "Second Article",
      "image": null,
      "abstract": "Nulla ullamcorper justo ex, vel ultricies augue tincidunt porta. Phasellus eros lorem, vehicula tincidunt tempor consectetur, eleifend molestie urna.",
      "content": "Duis tempus dolor nec ante ullamcorper consequat. Pellentesque sagittis mauris condimentum sollicitudin aliquet. Fusce tortor lorem, dignissim ac scelerisque at, blandit viverra leo. ",
      "createdBy": "",
      "created": "2020-12-17T09:11:46.262257"
    },
    {
      "id": "435d9b5b-17d7-437a-9b02-a18f711ec775",
      "title": "First Article",
      "image": null,
      "abstract": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Duis eros quam, scelerisque eu odio a, maximus gravida sapien. Proin velit sapien, placerat nec lorem sit amet, tempor egestas velit.",
      "content": "In hac habitasse platea dictumst. Nulla efficitur justo eu nisi commodo blandit. Integer tempus sit amet urna a lobortis. Praesent lacus ipsum, accumsan vitae lectus eget, sodales dapibus diam.",
      "createdBy": "",
      "created": "2020-12-17T09:11:46.2615"
    }
  ],
  "succeeded": true,
  "errors": null,
  "message": null
}
```

### Details of article
| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Details| GET    | /{culture}/api/Articles/{id}              | Fetches a single article by id.|

Call to this API method will retrive a single article with selected id.
Response data will be in the following format:
```
{
  "id": <guid>,
  "title": <string>,
  "image": <string>,
  "abstract": <string>",
  "content": <string>,
  "createdBy": <string>,
  "created": "2021-01-11T09:48:15.533Z"
}
```
Example response for `en-US/api/Articles/3fa85f64-5717-4562-b3fc-2c963f66afa6`:
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "title": "Second Article",
  "image": null,
  "abstract": "Nulla ullamcorper justo ex, vel ultricies augue tincidunt porta. Phasellus eros lorem, vehicula tincidunt tempor consectetur, eleifend molestie urna.",
  "content": "Duis tempus dolor nec ante ullamcorper consequat. Pellentesque sagittis mauris condimentum sollicitudin aliquet. Fusce tortor lorem, dignissim ac scelerisque at, blandit viverra leo. ",
  "createdBy": "",
  "created": "2020-12-17T09:11:46.262257"
}
```

### Create article
| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Create| POST    | /{culture}/api/Articles              | Adds a new article.|

Call to this API method will result in the creation of a new article according to the arguments passed in the request body. The format of the arguments in the request body is JSON.

Request body will be in the following format:
```
{
  "id": <guid>,
  "title": <string>,
  "image": <string>,
  "abstract": <string>",
  "content": <string>
}
```

The response to this call will return id of newly created article:
```
{
  <guid>
}
```

### Edit article
| Update    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Details| PUT    | /{culture}/api/Articles/{id}              | Updates an existing article selected by id.|

Call to this API method will result in the updating an article with selected id. Arguments are passed in the request body. The format of the arguments in the request body is JSON.

Request body will be in the following format:
```
{
  "id": <guid>,
  "title": <string>,
  "image": <string>,
  "abstract": <string>",
  "content": <string>
}
```
The response to this call will return status code 204 if article was edited correctly.

### Delete article
| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Delete| DELETE    | /{culture}/api/Articles/{id}              | Deletes an article with selected id.|

Call to this API method will result in deleting an article with selected id.
The response to this call will return status code 204 if article was deleted correctly.

## Discussions
Endpoint for handling discussions.

### List of discussions

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| List| GET    | /{culture}/api/Discussion              | Fetches lists of discussion with selected pagination filter.|

Call to this API method will retrive a list of discussion.
Response is paginated:
* its default page size is 10 and cannot be higher than 25
* default page number is 1 and cannot be lower than 1
These can be changed in request.

User can parametrize request:
* PageNumber (default: 1) - will returns chosen page number, i.e. `en-US/api/Discussion?PageNumber=2`
* PageSize (default: 10) - will set size of page of response, i.e. `en-US/api/Discussion?PageSize=4`

Response data will be in the following format:
```
{
   "data": [
    {
      "id": <guid>,
      "title": <string>,
      "description": <string>,
      "isPinned": <bool>,
      "isClosed": <bool>,
      "createdBy": "<string>,
      "created": "2021-01-15T09:52:17.879Z",
      "lastModifiedBy": <string>,
      "lastModified": "2021-01-15T09:52:17.879Z",
      "numberOfPosts": <int>,
      "posts": [
        {
          "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
          "body": <string>,
          "isPinned": <bool>,
          "createdBy": <string>,
          "created": "2021-01-15T10:39:54.874Z",
          "lastModifiedBy": <string>,
          "lastModified": "2021-01-15T10:39:54.874Z"
        }
      ]
    }
  ],
  "succeeded": <bool>,
  "errors": [
    <string>
  ],
  "message": <string>,
  "pageNumber": <int>,
  "pageSize": <int>,
  "firstPage": <string>,
  "lastPage": <string>,
  "totalPages": <int>,
  "totalRecords": <int>,
  "nextPage": <string>,
  "previousPage": <string>
}
```
Example response for `en-US/api/Discussions?PageNumber=2&PageSize=3`:
```json
{
  "pageNumber": 2,
  "pageSize": 3,
  "firstPage": "https://localhost:44324/en-US/api/Discussions?pageNumber=1&pageSize=3",
  "lastPage": "https://localhost:44324/en-US/api/Discussions?pageNumber=2&pageSize=3",
  "totalPages": 2,
  "totalRecords": 4,
  "nextPage": null,
  "previousPage": "https://localhost:44324/en-US/api/Discussions?pageNumber=1&pageSize=3",
  "data": [
    {
      "id": "dc08ef2d-3445-42d5-9c14-6dd3e5103681",
      "title": "Discussion No 3",
      "description": "Description of discussion no 3",
      "isPinned": false,
      "isClosed": false,
      "createdBy": "bob",
      "created": "2020-12-17T09:11:46.345329",
      "lastModifiedBy": null,
      "lastModified": null,
      "numberOfPosts": 3,
      "posts": [
        {
          "id": "91cddeb0-0b3e-4fd6-aefd-2197866bd96e",
          "body": "This is second post for this discussion 3",
          "isPinned": false,
          "createdBy": "bob",
          "created": "2020-12-17T09:11:46.345329",
          "lastModifiedBy": null,
          "lastModified": null
        },
        {
          "id": "94cbe258-362e-4ddc-bc8b-22265c951a94",
          "body": "This is first post for this discussion 3",
          "isPinned": false,
          "createdBy": "bob",
          "created": "2020-12-17T09:11:46.345329",
          "lastModifiedBy": null,
          "lastModified": null
        },
        {
          "id": "df7bf764-45df-42a6-8193-bef1f96f6e5f",
          "body": "This is third post for this discussion 3",
          "isPinned": false,
          "createdBy": "jane",
          "created": "2020-12-17T09:11:46.345326",
          "lastModifiedBy": null,
          "lastModified": null
        }
      ]
    }
  ],
  "succeeded": true,
  "errors": null,
  "message": null
}
```

### Details of discussion with list of posts

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Details| GET    | /{culture}/api/Discussions/{id}              | Feteches a single discussion by id with releted posts filtered by pagination filter|

Call to this API method will retrive a single discussion with selected id and all corelated posts filtered with use of pagination filter.
Response post part is paginated:
* its default page size is 10 and cannot be higher than 25
* default page number is 1 and cannot be lower than 1
These can be changed in request.

User can parametrize request:
* PageNumber (default: 1) - will returns chosen page number, i.e. `en-US/api/Discussion/dc08ef2d-3445-42d5-9c14-6dd3e5103681?PageNumber=2`
* PageSize (default: 10) - will set size of page of response, i.e. `en-US/api/Discussion/dc08ef2d-3445-42d5-9c14-6dd3e5103681?PageSize=4`
Response data will be in the following format:
```
{
  "id": <guid>,
  "title": <string>,
  "description": <string>,
  "isPinned": <bool>,
  "isClosed": <bool>,
  "createdBy": <string>,
  "created": "2021-01-15T11:02:04.636Z",
  "lastModifiedBy": <string>,
  "lastModified": "2021-01-15T11:02:04.636Z",
  "numberOfPosts": <int>,
  "posts": {
    "pageNumber": <int>,
    "pageSize": <int>,
    "firstsPage": <string>,
    "lastPage": <string>,
    "totalPages": <int>,
    "totalPosts": <int>,
    "nextPage": <string>,
    "previousPage": <string>,
    "data": [
      {
        "id": <guid>,
        "body": <string>,
        "isPinned": <bool>,
        "createdBy": <string>,
        "created": "2021-01-15T11:02:04.636Z",
        "lastModifiedBy": <string>,
        "lastModified": "2021-01-15T11:02:04.636Z"
      }
    ]
  }
}
```
Example response for `en-US/api/Discussions/dc08ef2d-3445-42d5-9c14-6dd3e5103681?PageNumber=2&PageSize=2`:
```json
{
  "id": "dc08ef2d-3445-42d5-9c14-6dd3e5103681",
  "title": "Discussion No 3",
  "description": "Description of discussion no 3",
  "isPinned": false,
  "isClosed": false,
  "createdBy": "bob",
  "created": "2020-12-17T09:11:46.345329",
  "lastModifiedBy": null,
  "lastModified": null,
  "numberOfPosts": 3,
  "posts": {
    "pageNumber": 2,
    "pageSize": 2,
    "firstsPage": "https://localhost:44324/en-US/api/Discussions/dc08ef2d-3445-42d5-9c14-6dd3e5103681?pageNumber=1&pageSize=2",
    "lastPage": "https://localhost:44324/en-US/api/Discussions/dc08ef2d-3445-42d5-9c14-6dd3e5103681?pageNumber=2&pageSize=2",
    "totalPages": 2,
    "totalPosts": 3,
    "nextPage": null,
    "previousPage": "https://localhost:44324/en-US/api/Discussions/dc08ef2d-3445-42d5-9c14-6dd3e5103681?pageNumber=1&pageSize=2",
    "data": [
      {
        "id": "df7bf764-45df-42a6-8193-bef1f96f6e5f",
        "body": "This is third post for this discussion 3",
        "isPinned": false,
        "createdBy": "jane",
        "created": "2020-12-17T09:11:46.345326",
        "lastModifiedBy": null,
        "lastModified": null
      }
    ]
  }
```

### Create discussion

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Create| POST    | /{culture}/api/Discussions              | Adds a new discussion.|

Call to this API method will result in the creation of a new discussion according to the arguments passed in the request body. The format of the arguments in the request body is JSON.

Request body will be in the following format:
```
{
  "id": <guid>,
  "title": <string>,
  "description": <string>,
  "postBody": <string>
}
```

The response to this call will return id of newly created discussion:
```
{
  <guid>
}
```

### Edit discussion
| Update    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Details| PUT    | /{culture}/api/Discussions/{id}              | Updates an existing discussion selected by id.|

Call to this API method will result in the updating an discussion with selected id. Arguments are passed in the request body. The format of the arguments in the request body is JSON.

Request body will be in the following format:
```
{
  "id": <guid>,
  "title": <string>,
  "description": <string>,
}
```
The response to this call will return status code 204 if a discussion was edited correctly.

### Delete discussion

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Delete| DELETE    | /{culture}/api/Discussions/{id}              | Deletes a discussion with selected id.|

Call to this API method will result in deleting a discussion with selected id.
The response to this call will return status code 204 if article was deleted correctly.

### Close discussion

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Close| PUT| /{culture}/api/Discussions/{id}/close              | Closes an existing opened discussion selected by id.|

Call to this API method will result in closing a discussion with selected id.
The response to this call will return status code 204 if a discussion was closed correctly.

### Open discussion

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Open| PUT| /{culture}/api/Discussions/{id}/open              | Opens an existing closed discussion selected by id.|

Call to this API method will result in opening a discussion with selected id.
The response to this call will return status code 204 if a discussion was opened correctly.

### Pin discussion

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Pin| PUT| /{culture}/api/Discussions/{id}/pin              | Pins an existing discussion selected by id.|

Call to this API method will result in pinning a discussion with selected id.
The response to this call will return status code 204 if a discussion was pinned correctly.

### Unpin discussion

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Unpin| PUT| /{culture}/api/Discussions/{id}/unpin              | Unpins an existing discussion selected by id.|

Call to this API method will result in unpinning a discussion with selected id.
The response to this call will return status code 204 if a discussion was unpinned correctly.

## Events
Endpoint for handling events.

### List of events

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| List| GET    | /{culture}/api/Events              | Fetches lists of events with selected pagination filter.|

Call to this API method will retrive a list of events.
Response is paginated:
* its default page size is 10 and cannot be higher than 25
* default page number is 1 and cannot be lower than 1
These can be changed in request.

User can parametrize request:
* PageNumber (default: 1) - will returns chosen page number, i.e. `en-US/api/Events?PageNumber=2`
* PageSize (default: 10) - will set size of page of response, i.e. `en-US/api/Events?PageSize=4`

Response data will be in the following format:
```
{
  "data": [
    {
      "id": <guid>,
      "title": <string>,
      "description": <string>,
      "category": <string>,
      "date": "2021-01-11T13:30:18.242Z",
      "city": <string>,
      "venue": <string>,
      "attendees": [
        {
          "username": <string>,
          "image": <string>,
          "isHost": <bool>
        }
      ]
    }
  ],
  "succeeded": <bool>,
  "errors": [
    <string>
  ],
  "message": <string>,
  "pageNumber": <int>,
  "pageSize": <int>,
  "firstPage": <string>,
  "lastPage": <string>,
  "totalPages": <int>,
  "totalRecords": <int>,
  "nextPage": <string>,
  "previousPage": <string>
}
```
Example response for `en-US/api/Events?PageNumber=2&PageSize=3`:
```json
{
  "pageNumber": 2,
  "pageSize": 3,
  "firstPage": "https://localhost:44324/en-US/api/Events?pageNumber=1&pageSize=3",
  "lastPage": "https://localhost:44324/en-US/api/Events?pageNumber=2&pageSize=3",
  "totalPages": 2,
  "totalRecords": 5,
  "nextPage": null,
  "previousPage": "https://localhost:44324/en-US/api/Events?pageNumber=1&pageSize=3",
  "data": [
    {
      "id": "1ab6877d-5b2c-4e65-944d-4782a3093638",
      "title": "Future Event 3",
      "description": "Event 3 months in future",
      "category": "drinks",
      "date": "2021-03-17T10:11:46.274448",
      "city": "Warsaw",
      "venue": "Pub",
      "attendees": [
        {
          "username": "bob",
          "image": null,
          "isHost": true
        },
        {
          "username": "tom",
          "image": null,
          "isHost": false
        }
      ]
    },
    {
      "id": "f2de53a9-0815-41fc-81ce-02acc7e909ac",
      "title": "Future Event 2",
      "description": "Event 2 months in future",
      "category": "meeting",
      "date": "2021-02-17T10:11:46.274447",
      "city": "Danzig",
      "venue": "Italian Restaurant",
      "attendees": [
        {
          "username": "tom",
          "image": null,
          "isHost": true
        },
        {
          "username": "jane",
          "image": null,
          "isHost": false
        }
      ]
    }
  ],
  "succeeded": true,
  "errors": null,
  "message": null
}
```

### Details of event

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Details| GET    | /{culture}/api/Events/{id}              | Fetches a single event by id.|

Call to this API method will retrive a single event with selected id.
Response data will be in the following format:
```
{
   "id": <guid>,
   "title": <string>,
   "description": <string>,
   "category": <string>,
   "date": "2021-01-11T13:30:18.242Z",
   "city": <string>,
   "venue": <string>,
   "attendees": [
     {
       "username": <string>,
       "image": <string>,
       "isHost": <bool>
     }
   ]
}
```
Example response for `en-US/api/Events/1ab6877d-5b2c-4e65-944d-4782a3093638`:
```json
{
  "id": "1ab6877d-5b2c-4e65-944d-4782a3093638",
  "title": "Future Event 3",
  "description": "Event 3 months in future",
  "category": "drinks",
  "date": "2021-03-17T10:11:46.274448",
  "city": "Warsaw",
  "venue": "Pub",
  "attendees": [
    {
      "username": "bob",
      "image": null,
      "isHost": true
    },
    {
      "username": "tom",
      "image": null,
      "isHost": false
    }
  ]
}
```

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Create| POST    | /{culture}/api/Events              | Adds a new event.|

Call to this API method will result in the creation of a new event according to the arguments passed in the request body. The format of the arguments in the request body is JSON.

Request body will be in the following format:
```
{
   "id": <guid>,
   "title": <string>,
   "description": <string>,
   "category": <string>,
   "date": "2021-01-11T13:30:18.242Z",
   "city": <string>,
   "venue": <string>
}
```

The response to this call will return id of newly created event:
```
{
  <guid>
}
```

### Edit event
| Update    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Details| PUT    | /{culture}/api/Events/{id}              | Updates an existing event selected by id.|

Call to this API method will result in the updating an event with selected id. Arguments are passed in the request body. The format of the arguments in the request body is JSON.

Request body will be in the following format:
```
{
   "id": <guid>,
   "title": <string>,
   "description": <string>,
   "category": <string>,
   "date": "2021-01-11T13:30:18.242Z",
   "city": <string>,
   "venue": <string>
}
```
The response to this call will return status code 204 if an event was edited correctly.

### Delete article
| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Delete| DELETE    | /{culture}/api/Events/{id}              | Deletes an event with selected id.|

Call to this API method will result in deleting an event with selected id.
The response to this call will return status code 204 if an event was deleted correctly.

### Subscribe event

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Subscribe | POST    | /{culture}/api/Events/{id}/subscribe              | Subscribes user to event with selected id.|

Call to this API method will result in subscribing current logged user to event with selected id.
The response to this call will return status code 204 if user was subscribed correctly to the event.

### Unsubscribe event

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Unsubscribe | DELETE | /{culture}/api/Events/{id}/subscribe              | Unsubscribes user from event with selected id.|

Call to this API method will result in unsubscribing current logged user from event with selected id.
The response to this call will return status code 204 if user was unsubscribed correctly from the event.

## Photos
Endpoint for handling photos.

### Add photo

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Add| POST    | /{culture}/api/Photos| Adds a new photo.|

Call to this API method will result in the creation of a new photo. The new photo is binary file that comes from form.

The response to this call will return data of newly created photo:
```
{
  "id": <string>,
  "url": <string>,
  "isMain": <bool>
}
```
### Delete photo

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Delete| DELETE | /{culture}/api/Photos/{id}              | Deletes a photo with selected id.|

Call to this API method will result in deleting photo with selected id.
The response to this call will return status code 204 if a photo was deleted correctly.

### Set photo main

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| SetMain| PUT| /{culture}/api/Events/{id}/subscribe              | Sets photo with selected id as a main photo.|

Call to this API method will result in setting a photo with selected id as a main user photo.
The response to this call will return status code 204 if photo was set correctly as a main photo.

## Posts
Endpoint for handling posts.

### Create post

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Create| POST    | /{culture}/api/Posts | Adds a new post.|

Call to this API method will result in the creation of a new post according to the arguments passed in the request body. The format of the arguments in the request body is JSON.

Request body will be in the following format:
```
{
  "id": <guid>,
  "discussionId": <guid>,
  "body": <string>
}
```

The response to this call will return id of newly created post:
```
{
  <guid>
}
```

### Edit post

| Update    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Details| PUT    | /{culture}/api/Posts/{id}              | Updates an existing post selected by id.|

Call to this API method will result in the updating a post with selected id. Arguments are passed in the request body. The format of the arguments in the request body is JSON.

Request body will be in the following format:
```
{
  "id": <guid>,
  "body": <string>,
}
```
The response to this call will return status code 204 if a post was edited correctly.

### Delete post

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Delete| DELETE    | /{culture}/api/Posts/{id}              | Deletes a post with selected id.|

Call to this API method will result in deleting a post with selected id.
The response to this call will return status code 204 if a post was deleted correctly.

### Pin post

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Pin| PUT| /{culture}/api/Posts/{id}/pin              | Pins an existing post selected by id.|

Call to this API method will result in pinning a post with selected id.
The response to this call will return status code 204 if a post was pinned correctly.

### Unpin post
| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Unpin| PUT| /{culture}/api/Posts/{id}/unpin              | Unpins an existing post selected by id.|

Call to this API method will result in unpinning a post with selected id.
The response to this call will return status code 204 if a post was unpinned correctly.

## Profiles
Endpoint for handling profiles.

### Get profile

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Details| GET    | /{culture}/api/Profiles/{username}              | Fetches a single user profile by username.|

Call to this API method will retrive a single user profile by username.
Response data will be in the following format:
```
{
  "username": <string>,
  "image": <string>,
  "bio": <string>,
  "photos": [
    {
      "id": <string>,
      "url": <string>,
      "isMain": <bool>
    }
  ]
}
```
Example response for `en-US/api/Profiles/bob`:
```json
{
  "username": "bob",
  "image": "https://res.cloudinary.com/socialknow/image/upload/v2508200349/c2y3qalp4uumwfxdzxmo.jpg",
  "bio": null,
  "photos": [
    {
      "id": "c2y3qalp4ugmwfxdzxmo",
      "url": "https://res.cloudinary.com/socialknow/image/upload/v2508200349/c2y3qalp4uumwfxdzxmo.jpg",
      "isMain": true
    }
  ]
}
```

## User
Endpoint for handling users and roles.

### Get current user
| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| CurrentUser| GET    | /{culture}/api/User              | Fetches a current logged user.|

Call to this API method will retrive a currently logged in user data.
Response data will be in the following format:
```
{
  "username": <string>,
  "token": <string>,
  "image": <string>
}
```
Example response for `en-US/api/User`:
```json
{
  "username": "bob",
  "token": "eyJhbTciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJuYW1laWQiOiJhZG1pbmlzdHJhdG9yIiwicm9sZSI6IkFkbWluaXN0cmF0b3IiLCJuYmYiOjE2MTA3MTY0ODUsImV4cCI6MTYxMTMyMTI4NSwjaWF0IjoxNjEwNzE2NDg1fQ.JVc1KRNLiVkwJ2jCf03TrFUt0MUTkerXiyQu6qGU61hHbTcIuwErbA9aPkRLeLgLgu_TX7j6zW-yCbRDIWHwFA",
  "image": "https://res.cloudinary.com/socialknow/image/upload/v9808200349/c2y3qalp4ugmwfxdzmxo.jpg"
}
```

### Delete user
| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Delete| DELETE| /{culture}/api/User              | Delete selected user by username.|

Call to this API method will delete user selected by username provided in query string.
Example request to delete user with username "Bob":
`en-US/api/User?username=Bob`
The response to this call will return status code 204 if an user was deleted correctly.

### Register new user

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Register| POST    | /{culture}/api/User/register| Register a new user.|

Call to this API method will result in the creation of a new user with provided user register credentials. The format of the arguments in the request body is JSON.

Request body will be in the following format:
```
{
  "username": <string>,
  "email": <string>,
  "password": <string>
}
```

The response to this call will return data of newly created user:
```
{
  "username": <string>,
  "token": <string>,
  "image": <string>
}
```

### Log in user

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| Login| POST    | /{culture}/api/User/login| Logs in an existing user.|

Call to this API method will result in the logging in an user if provided login credentials are correct. The format of the arguments in the request body is JSON.

Request body will be in the following format:
```
{
  "username": <string>,
  "password": <string>
}
```

The response to this call will return data of logged in user:
```
{
  "username": <string>,
  "token": <string>,
  "image": <string>
}
```

### Add new role to user

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| AdRoleToUser| POST    | /{culture}/api/User/role| Adds new role to selected user.|

Call to this API method will result in assigning role to the selected user. The format of the arguments in the request body is JSON.

Request body will be in the following format:
```
{
  "username": <string>,
  "role": <string>
}
```

The response to this call will return status code 204 if a role was assigned correctly.

### Delete role from user

| Command    | Method | Route                   | Description                                             |
|------------|--------|-------------------------|---------------------------------------------------------|
| RemoveRoleFromUser| DELETE| /{culture}/api/User/role| Deletes provided role from selected user.|

Call to this API method will result in deleting role from selected user. The format of the arguments in the request body is JSON.

Request body will be in the following format:
```
{
  "username": <string>,
  "role": <string>
}
```

The response to this call will return status code 204 if a role was deleted from user correctly.
