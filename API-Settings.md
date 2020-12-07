## Table of Contents

- [Description](#description)
- [Model](#model)
- [Routes](#routes)
  - [Create settings](#create-settings)
  - [Get settings](#get-settings)
  - [Delete settings](#delete-settings)
  
  
## Description

Content for UI panels in different languages for the [TaskTracker](https://github.com/JetBrains-Research/task-tracker-plugin) plugin.

## Model

### Model description

Field | Type | Description
---   | --- | ---
**en**       |  Object          | content in English
**...**      |  Object          | content in the _different_ languages

The public fields of settings:

Field | Type | Description
---   | --- | --- 
**...**       |  List of objects  | content in different languages. See an example of the response bellow

Available languages:

- **en** - English
- **ru** - Russian

#### An example of the response

```
[
  {
    "surveyPane": 
    [
      { "key": "en" },
      {
        "age": "Age",
        "gender": "Gender",
        "experience": "Program experience",
        "country": "Country",
        "years": "Full years",
        "months": "Months",
        "startSession": "Start the session"
      },
      { "key": "ru" },
      {
        "age": "Возраст",
        "gender": "Пол",
        "experience": "Опыт программирования",
        "country": "Страна",
        "years": "Полных лет",
        "months": "Месяцев",
        "startSession": "Начать работу"
      }
    ],
    "taskChoosePane": 
    [
      { "key": "en" },
      {
        "chooseTask": "Choose the task",
        "finishSession": "Finish the session",
        "startSolving": "Start solving"
      },
      { "key": "ru" },
      {
        "chooseTask": "Выберите задачу",
        "finishSession": "Закончить работу",
        "startSolving": "Начать решение"
      }
    ],
    "taskPane": 
    [
      { "key": "en" },
      {
        "inputData": "Input data",
        "outputData": "Output data",
        "submit": "Submit",
        "backToTasks": "Back to the tasks"
      },
      { "key": "ru" },
      {
        "inputData": "Входные данные",
        "outputData": "Выходные данные",
        "submit": "Отправить решение",
        "backToTasks": "Вернуться к задачам"
      }
    ],
    "finishPane": 
    [
      { "key": "en" },
      {
        "praise": "Nicely done!",
        "backToSurvey": "Back to the survey",
        "finalMessage": "Do not forget to remove the plugin",
        "backToTasks": "Back to the tasks"
      },
      { "key": "ru" },
      {
        "praise": "Отличная работа!",
        "backToSurvey": "Вернуться к анкете",
        "finalMessage": "Не забудьте удалить плагин",
        "backToTasks": "Вернуться к задачам"
      }
    ]
  }
]
```

## Routes

### Create settings

#### Route

URL | Type | Description
---   | --- | --- 
`/api/settings`     | `POST`    | create settings in the database

**Note**: you can create only _one_ exemplar of the settings in the database

#### The query body

Parameter | Type | Description
---   | --- | --- 
**descriptions**     | List of objects    | settings description in the different languages

#### An example of the query body

```
{
  "descriptions": 
  [
    {
      "language": "en",
      "info": {
        "surveyPane": {
          "age": "Age",
          "gender": "Gender",
          "experience": "Programming experience",
          "country": "Country",
          "years": "Full years",
          "months": "Months",
          "startSession": "Start the session"
        },
        "taskChoosePane": {
          "chooseTask": "Choose the task",
          "finishSession": "Finish the session",
          "startSolving": "Start solvin"
        },
        "taskPane": {
          "inputData": "Input data",
          "outputData": "Output data",
          "submit": "Submit"
        },
        "finishPane": {
          "praise": "Nicely done!",
          "backToSurvey": "Back to the survey",
          "finalMessage": "Do not forget to remove the plugin"
        },
        "commonText": {
          "backToTasks": "Back to the tasks"
        }
      }
    },
    {
      "language": "ru",
      "info": {
        "surveyPane": {
          "age": "Возраст",
          "gender": "Пол",
          "experience": "Опыт программирования",
          "country": "Страна",
          "years": "Полных лет",
          "months": "Месяцев",
          "startSession": "Начать работу"
        },
        "taskChoosePane": {
          "chooseTask": "Выберите задачу",
          "finishSession": "Закончить работу",
          "startSolving": "Начать решение"
        },
        "taskPane": {
          "inputData": "Входные данные",
          "outputData": "Выходные данные",
          "submit": "Отправить решение"
        },
        "finishPane": {
          "praise": "Отличная работа!",
          "backToSurvey": "Вернуться к анкете",
          "finalMessage": "Не забудьте удалить плагин"
        },
        "commonText": {
          "backToTasks": "Вернуться к задачам"
        }
      }
    }
  ]
}
```

#### Response

The public fields of settings.

---



### Get settings

#### Route

URL | Type | Description
---   | --- | --- 
`/api/settings`     | `GET`    | get settings

#### The query body

Empty body.

#### Response

The public fields of settings.

---



### Delete settings

#### Route

URL | Type | Description
---   | --- | --- 
`/api/settings`     | `DELETE`    | delete settings

#### The query body

Empty body.

#### Response

The public fields of settings.
