# Store user solution snapshots

## Table of Contents

- [Description](#description)
  - [Model](#model)
  - [Public fields](#public-fields)
- [Operations](#operations)
  - [Create a data item](#create-a-data-item)
  - [Get all data items](#get-all-data-items)
  - [Get the data item](#get-the-data-item)

## Description

The model stores _user files_--- on the server from the [TaskTracker](https://github.com/JetBrains-Research/task-tracker-plugin) plugin.

### Model

Field | Type | Description
---   | --- | ---
`id` |  String | Internal MongoDB [ObjectId](https://docs.mongodb.com/manual/reference/method/ObjectId/).
`externalDiId` |  Integer | External ID represented in public fields as `id`.---
`codePath` |  String | Path to the _user file_ with----.
`activityTrackerKey` |  String | External _activity-tracker ID_.---

<!---is `externalDiId`  used in responses and queries (public fields) as `id`?
what is user file? with solution snapshots?--->


### Public fields

Field | Type | Description
---   | --- | ---
`id` |  Integer | External ID.--
`codePath` |  String | Path to the _code tracker file_. ---
`activityTrackerKey` |  String | external activity-tracker-item ID.--- It can be `-1`, if the activity-tracker-item does not exist.


## Operations

### Create a data item
<!---Does it mean upload a file from plugin on server?
How do I save on the server all user files at once?-->

#### Operation

Endpoint | Method | Description
---   | --- | --- 
`/api/data-item`    | `POST` | Create a new data item in the database.

#### Request parameters

Parameter | Type | Description
---   | --- | --- 
`tasktracker`     | File    | TaskTracker file (in .csv format).
`activityTrackerKey`     | Number    | activity-tracker-item external ID. Optional.

<!---activity-tracker-item external id. where do i get it?--->

#### Response

The external ID of the data item.

#### Request example in Postman

<img src="./images/api_data_item_post.png">


---

### Get all data items

<!--- = download file(s) from the server?--->

#### Operation

Endpoint | Method | Description
---   | --- | --- 
`/api/data-item/all`| `GET`  | Get all data items.


#### Request parameters

Empty body.

#### Response

Array of data items. Each data item has the public fields of the data item model.

---

### Get the data item

#### Operation

Endpoint | Method | Description
---   | --- | --- 
`/api/data-item/:id`| `GET`  | Get a data item by its external ID.

#### Request parameters

Empty body.

#### Response

Public fields of the data item.

