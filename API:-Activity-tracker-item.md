## Table of Contents

- [Description](#description)
- [Model](#model)
- [Routes](#routes)
  - [Create an activity-tracker-item](#create-an-activity-tracker-item)
  - [Get all activity-tracker-items](#get-all-activity-tracker-items)
  - [Get the activity-tracker-item](#get-the-activity-tracker-item)
  - [Change the activity-tracker-item](#change-the-activity-tracker-item)

## Description

The model stores _activity-tracker files_ from the [codetracker](https://github.com/JetBrains-Research/codetracker) plugin.

## Model

Field | Type | Description
---   | --- | ---
**id** |  ObjectId  |  internal [MongoDB id](https://docs.mongodb.com/manual/reference/method/ObjectId/)
**externalAtiId** |  Integer | external id
**codePath** |  String | path for the _activity tracker file_

The public fields of the activity-tracker-item:

Field | Type | Description
---   | --- | ---
**externalAtiId** |  Integer | external id
**codePath** |  String | path for the _activity tracker file_. It can be `null`


## Routes

### Create an activity-tracker-item

#### Route

URL | Type | Description
---   | --- | --- 
`/api/activity-tracker-item`    | `POST` | create a new activity-tracker-item in the database

#### The query body

Empty body.

#### Response

The public fields of the activity-tracker-item.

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



### Change the activity-tracker-item

#### Route

URL | Type | Description
---   | --- | --- 
`/api/activity-tracker-item/:id`| `PUT`  | replace activity-tracker `codePath`


#### The query body

Parameter | Type | Description
---   | --- | --- 
**activitytracker**     | File    | activity-tracker file


#### Response

The public fields of the activity-tracker-item.

