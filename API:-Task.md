## Table of Contents

- [Description](#description)
- [Model](#model)
- [Routes](#routes)
  - [Create a task](#create-a-task)
  - [Get all tasks](#get-all-tasks)
  - [Get the task](#get-the-task)
  - [Delete the task](#delete-the-task)

## Description

The model stores _tasks_ from the [codetracker](https://github.com/JetBrains-Research/codetracker) plugin.

## Model

Field | Type | Description
---   | --- | ---
**key**      |  String          | the task key. It must be unique
**examples** |  List of objects | list of the examples of code. Each item has two fields: **input** (type - `String`) and input (**output** - `String`) 
**en**       |  Object          | detail description for the task in English
**...**      |  Object          | detail description for the task in the _different_ languages

Available languages:

- **en** - English
- **ru** - Russian

**TODO: add language**

## Routes

### Create a task

URL | Type | Description
---   | --- | --- 
`/api/task`     | `POST`    | create a new task in the database


### Get all tasks

### Get the task

### Delete the task

**TODO**