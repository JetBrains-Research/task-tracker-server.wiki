## Table of Contents

- [Description](#description)
- [Model](#model)
- [Routes](#routes)
  - [Create a data-item](#create-a-data-item)
  - [Get all data-items](#get-all-data-items)
  - [Get the data-item](#get-the-data-item)

## Description

The model stores _user files_ from the [TaskTracker](https://github.com/JetBrains-Research/task-tracker-plugin) plugin.

## Model

Field | Type | Description
---   | --- | ---
**id** |  [ObjectId](https://docs.mongodb.com/manual/reference/method/ObjectId/)  |  internal **MongoDB** id
**externalDiId** |  Integer | external id
**codePath** |  String | path for the _user file_
**activityTrackerKey** |  String | external _activity-tracker id_

The public fields of the data-item:

Field | Type | Description
---   | --- | ---
**id** |  Integer | external id
**codePath** |  String | path for the _code tracker file_
**activityTrackerKey** |  String | external activity-tracker-item id. It can be `-1`, if the activity-tracker-item does not exist


## Routes

### Create a data-item

#### Route

URL | Type | Description
---   | --- | --- 
`/api/data-item`    | `POST` | create a new data-item in the database

#### The query body

Parameter | Type | Description
---   | --- | --- 
**codetracker**     | File    | codetracker file
**activityTrackerKey**     | Number    | activity-tracker-item external id. It is an optional parameter

#### Response

The public fields of the data-item.

---

### Get all data-items

#### Route

URL | Type | Description
---   | --- | --- 
`/api/data-item/all`| `GET`  | get all data-items


#### The query body

Empty body.

#### Response

List of the data-items. Each data-item has the public fields of the data-item model.

---

### Get the data-item

#### Route

URL | Type | Description
---   | --- | --- 
`/api/data-item/:id`| `GET`  | get data-item by external id

#### The query body

Empty body.

#### Response

The public fields of the data-item.

