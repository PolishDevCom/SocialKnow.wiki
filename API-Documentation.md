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
Currently there are two cultures implemented:
* en-US - errors and messages in english,
* pl-PL - errors and messages in polish

To select the appropriate language, it should be placed in the query url in the {culture} part.
