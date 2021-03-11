## Table of Contents

- [Description](#description)
- [Model](#model)
- [Routes](#routes)
  - [Create an activity-tracker-item](#create-an-activity-tracker-item)
  - [Get all activity-tracker-items](#get-all-activity-tracker-items)
  - [Get the activity-tracker-item](#get-the-activity-tracker-item)

## Description

The model stores _activity-tracker files_ in the server from the [TaskTracker](https://github.com/JetBrains-Research/task-tracker-plugin) plugin.

## Model

Field | Type | Description
---   | --- | ---
**id** |  ObjectId  |  internal [MongoDB id](https://docs.mongodb.com/manual/reference/method/ObjectId/)
**externalAtiId** |  Integer | external id
**codePath** |  String | path for the _activity tracker file_
**createdAt** |  Date | created date

The public fields of the activity-tracker-item:

Field | Type | Description
---   | --- | ---
**id** |  Integer | external id
**codePath** |  String | path for the _activity tracker file_. It can be `null`
**createdAt** |  Date | created date


## Routes

### Create an activity-tracker-item

#### Route

URL | Type | Description
---   | --- | --- 
`/api/activity-tracker-item`    | `POST` | create a new activity-tracker-item in the database

#### The query body

Parameter | Type | Description
---   | --- | --- 
**activitytracker**     | File    | activitytracker file (in `csv` format)

#### Response

The external id of the activity-tracker-item.

## A query example using the Postman tool

<img src="./images/api_activity_tracker_post.png">

---



### Get all activity-tracker-items

#### Route

URL | Type | Description
---   | --- | --- 
`/api/activity-tracker-item/all`| `GET`  | get all activity-tracker-items


#### The query body

Empty body.

#### Response

List of the activity-tracker-items. Each activity-tracker-item has the public fields of the activity-tracker-item model.

---


### Get the activity-tracker-item

#### Route

URL | Type | Description
---   | --- | --- 
`/api/activity-tracker-item/:id`| `GET`  | get activity-tracker-item by external id

#### The query body

Empty body.

#### Response

The public fields of the activity-tracker-item.

---


