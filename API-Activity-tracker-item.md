## Table of Contents

- [Description](#description)
  - [Model](#model)
  - [Public fields](#public-fields)
- [Operations](#operations)
  - [Create an activity tracker item](#create-an-activity-tracker-item)
  - [Get all activity tracker items](#get-all-activity-tracker-items)
  - [Get the activity tracker item](#get-the-activity-tracker-item)

## Description

The model stores _activity-tracker files_ in the server from the [TaskTracker](https://github.com/JetBrains-Research/task-tracker-plugin) plugin.
<!---clarify --->

### Model

Field | Type | Description
---   | --- | ---
`id` |  String | Internal MongoDB [ObjectId](https://docs.mongodb.com/manual/reference/method/ObjectId/).
`externalAtiId` |  Integer | External ID ---represented as `id` in public fields.
`codePath` |  String | Path to the _activity tracker file_.---
`createdAt` |  Date | Creation date.

### Public fields

Field | Type | Description
---   | --- | ---
`id` |  Integer | External ID.
`codePath` |  String | Path to the _activity tracker file_. Can be `null`.
`createdAt` |  Date | Creation date.


## Operations

### Create an activity tracker item
<!---clarify --->
#### Operation

Endpoint | Method | Description
---   | --- | --- 
`/api/activity-tracker-item`    | `POST` | Create a new activity tracker item in the database.

#### Request parameters

Parameter | Type | Description
---   | --- | --- 
`activitytracker`     | File    | activitytracker file (in `csv` format).<!---clarify --->

#### Response

The external ID of the activity tracker item.

#### Request example in Postman

<img src="./images/api_activity_tracker_post.png">

---



### Get all activity tracker items

#### Operation

Endpoint | Method | Description
---   | --- | --- 
`/api/activity-tracker-item/all`| `GET`  | Get all activity tracker items.


#### The query body

Empty body.

#### Response

List of activity tracker items. Each activity tracker item has the public fields of the activity-tracker-item model.<!---clarify --->

---


### Get the activity tracker item

#### Operation

Endpoint | Method | Description
---   | --- | --- 
`/api/activity-tracker-item/:id`| `GET`  | Get an activity tracker item by its external ID.

#### Request parameters

Empty body.

#### Response

Public fields of the activity tracker item.

---


