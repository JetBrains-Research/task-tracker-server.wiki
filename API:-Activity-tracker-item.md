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

## Routes

### Create an activity-tracker-item

### Get all activity-tracker-items

### Get the activity-tracker-item

### Change the activity-tracker-item

**TODO**