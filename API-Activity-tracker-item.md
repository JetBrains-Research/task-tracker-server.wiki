# Store user activity logs

## Table of Contents

- [Description](#description)
  - [Model](#model)
  - [Public fields](#public-fields)
- [Operations](#operations)
  - [Create an Activity Tracker item](#create-an-activity-tracker-item)
  - [Get Activity Tracker items](#get-activity-tracker-items)
  - [Get an Activity Tracker item](#get-an-activity-tracker-item)

## Description

The model stores Activity Tracker logs with user actions from associated [TaskTracker plugins](https://github.com/JetBrains-Research/task-tracker-plugin) in the database. First, the plugins GET the IDs of Activity Tracker logs (one per workstation) from the server, then the files are loaded in the database (POST).

When sent to the TaskTracker server, Activity Tracker actions are filtered and include only those that were made when working with task files (automatically created by TaskTracker plugin); all paths, the username, and project name are removed. Then the Activity Tracker log on the user workstation is purged, and new subsequent actions are registered from scratch.

### Model

Field | Type | Description
---   | --- | ---
`id` |  String | Internal MongoDB [ObjectId](https://docs.mongodb.com/manual/reference/method/ObjectId/).
`externalAtiId` |  Integer | External ID collected from the file `id` in public fields.
`codePath` |  String | Path to the Activity Tracker log.
`createdAt` |  Date | Creation date.

### Public fields

Field | Type | Description
---   | --- | ---
`id` |  Integer | External ID.
`codePath` |  String | Path to the Activity Tracker log. Can be `null`.
`createdAt` |  Date | Creation date.


## Operations

### Create an Activity Tracker item

#### Operation

Endpoint | Method | Description
---   | --- | --- 
`/api/activity-tracker-item`    | `POST` | Save an Activity Tracker log in the database.

#### Request parameters

Parameter | Type | Description
---   | --- | --- 
`activitytracker`     | File    | Activity Tracker log (in .csv format).

#### Response

The external ID of the Activity Tracker log.

#### Request example in Postman

<img src="./images/api_activity_tracker_post.png">

---



### Get Activity Tracker items

#### Operation

Endpoint | Method | Description
---   | --- | --- 
`/api/activity-tracker-item/all`| `GET`  | Get metadata for all Activity Tracker logs.


#### Request parameters 

Empty body.

#### Response

List of Activity Tracker logs with metadata&mdash;public fields of the `activity-tracker-item` model.

---


### Get an Activity Tracker item

#### Operation

Endpoint | Method | Description
---   | --- | --- 
`/api/activity-tracker-item/:id`| `GET`  | Get metadata for an Activity Tracker log by its external ID.

#### Request parameters

Empty body.

#### Response

Metadata for the respective Activity Tracker log&mdash;public fields of the `activity-tracker-item` model.

---


