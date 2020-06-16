## Table of Contents

- [Description](#description)
- [Model](#model)
- [Routes](#routes)
  - [Create a data-item](#create-a-data-item)
  - [Get all data-items](#get-all-data-items)
  - [Get the data-item](#get-the-data-item)

## Description

The model stores _user files_ from the [codetracker](https://github.com/JetBrains-Research/codetracker) plugin.

## Model

Field | Type | Description
---   | --- | ---
**id** |  [ObjectId](https://docs.mongodb.com/manual/reference/method/ObjectId/)  |  internal **MongoDB** id
**externalDiId** |  Integer | external id
**codePath** |  String | path for the _user file_
**activityTrackerKey** |  String | external _activity-tracker id_

## Routes

### Create a data-item

### Get all data-items

### Get the data-item

**TODO**