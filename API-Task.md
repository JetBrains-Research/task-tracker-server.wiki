## Table of Contents

- [Description](#description)
- [Model](#model)
- [Routes](#routes)
  - [Create a task](#create-a-task)
  - [Get all tasks](#get-all-tasks)
  - [Get the task](#get-the-task)
  - [Delete the task](#delete-the-task)

## Description

The model stores _tasks_ from the [TaskTracker](https://github.com/JetBrains-Research/task-tracker-plugin) plugin.

## Model

### Model description

Field | Type | Description
---   | --- | ---
**key**      |  String          | the task key. It must be unique
**examples** |  List of objects | list of the examples of code. Each item has two fields: **input** (type - `String`) and **output** (type - `String`) 
**en**       |  Object          | detail description for the task in English
**...**      |  Object          | detail description for the task in the _different_ languages

The public fields of the task:

Field | Type | Description
---   | --- | --- 
**key**     | String    | key of the task
**examples**     | List of objects    | list of the examples of code
**infoTranslation**|  List of objects  | detail description for the task in the different languages. Seen an example of the response bellow

Available languages in the default configuration:

- **en** - English
- **ru** - Russian

#### An example of the response

```
{
  "key": "max_digit",
  "examples": 
  [
    {
      "input": "11111111",
      "output": "1"
    },
    {
      "input": "123034655943",
      "output": "9"
    },
    {
      "input": "4",
      "output": "4"
    }
  ],
  "infoTranslation": 
  [
    { "key":"en" },
    {
      "name": "Max digit",
      "description": "Find the largest digit in a string of digits.",
      "input": "The program receives a string of nonzero length containing only digits.",
      "output": "Print the maximum digit that appears in the input string."
    },
    { "key":"ru" },
    {
      "name": "Наибольшая цифра",
      "description": "Найти наибольшую цифру в строке, состоящей из цифр.",
      "input": "Программа получает на вход строку ненулевой длины, содержащую только десятичные цифры.",
      "output": "Выведите максимальную цифру, которая встречается во введенной строке."
    }
  ]
}
```

## Routes

### Create a task

#### Route

URL | Type | Description
---   | --- | --- 
`/api/task`     | `POST`    | create a new task in the database

#### The query body

Parameter | Type | Description
---   | --- | --- 
**key**     | String    | key of the task. It must be unique in the database
**descriptions**     | List of objects    | description of the task in the different languages
**examples**     | List of objects    | list of the examples of code

#### An example of the query body

```
{
  "key": "max_digit",
  "descriptions": 
  [
    {
      "language": "en",
      "info": {
        "name": "Max digit",
        "description": "Find the largest digit in a string of digits.",
        "input": "The program receives a string of nonzero length containing only digits.",
        "output": "Print the maximum digit that appears in the input string."
      }
    },
    {
      "language": "ru",
      "info": {
        "name": "Наибольшая цифра",
        "description": "Найти наибольшую цифру в строке, состоящей из цифр.",
        "input": "Программа получает на вход строку ненулевой длины, содержащую только десятичные цифры.",
        "output": "Выведите максимальную цифру, которая встречается во введенной строке."
      }
    }
  ],
  "examples": 
  [
    {
      "input": "11111111",
      "output": "1"
    },
    {
      "input": "123034655943",
      "output": "9"
    },
    {
      "input": "4",
      "output": "4"
    }
  ] 
}
```

#### Response

The public fields of the task.

## A query example using the Postman tool

<img src="./images/api_task_post.png">

---


### Get all tasks

#### Route

URL | Type | Description
---   | --- | --- 
`/api/task/all`     | `GET`    | get all tasks

#### The query body

Empty body.

#### Response

List of the tasks. Each task has the public fields of the task model.


---


### Get the task

#### Route

URL | Type | Description
---   | --- | --- 
`/api/task/:key`     | `GET`    | get task by key

#### The query body

Empty body.

#### Response

The public fields of the task.


---


### Delete the task

#### Route

URL | Type | Description
---   | --- | --- 
`/api/task/:key`     | `DELETE`    | delete task by key


#### The query body

Empty body.

#### Response

The public fields of the task.
