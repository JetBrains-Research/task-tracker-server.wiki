## Table of Contents

- [Description](#description)
- [Model](#model)
- [Routes](#routes)
  - [Create settings](#create-settings)
  - [Get settings](#get-settings)
  - [Delete settings](#delete-settings)
  
  
## Description

Content for UI panels in different languages for the [codetracker](https://github.com/JetBrains-Research/codetracker) plugin.

## Model

### Model description

Field | Type | Description
---   | --- | ---
**en**       |  Object          | content in English
**...**      |  Object          | content in the _different_ languages

The public fields of settings:

Field | Type | Description
---   | --- | --- 
**en**       |  Object          | content in English
**...**      |  Object          | content in the _different_ languages

Available languages:

- **en** - English
- **ru** - Russian

#### An example of the response

```
{
     "en": {
        "profile": {
            "age": "Age",
            "experience": "Programming experience",
            "country": "Country"
        },
        "actions": {
            "returnToProfile": "Return to profile",
            "returnToTasks": "Return to the tasks",
            "startNewTask": "Start to solve a new task",
            "finishWork": "Finish work",
            "chooseTask": "Choose a task",
            "sendSolution": "Send the solution"
        },
        "task": {
            "name": "Task name",
            "input": "Input data",
            "output": "Output data"
        },
        "finalScreen": {
            "header": "Great job!",
            "notification": "Do not forget to remove the plugin"
        }
    },
        
    "ru": {
        "profile": {
            "age": "Возраст",
            "experience": "Опыт программирования",
            "country": "Страна"
        },
        "actions": {
            "returnToProfile": "Вернуться к профилю",
            "returnToTasks": "Вернуться к задачам",
            "startNewTask": "Выбрать новую задачу",
            "finishWork": "Закончить работу",
            "chooseTask": "Выберите задачу",
            "sendSolution": "Отправить решение"
        },
        "task": {
            "name": "Название задачи",
            "input": "Входные данные",
            "output": "Выходные данные"
        },
        "finalScreen": {
            "header": "Отличная работа!",
            "notification": "Не забудьте удалить плагин"
        }
    }
}
```

### Add new language

To add _a new language_ to do the following steps:

1. Add a new language to the `LANGUAGES` variable from the [const file](https://github.com/nbirillo/coding-assistant-server/blob/master/consts/consts.js).
2. Add a new language to the Settings model from the [settings model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/settings/settings.js). For example:
 ```
 de: { type: Schema.ObjectId, ref: 'SettingsDescription' }
 ``` 

**Note**: you also should to add the new language to the [task model](https://github.com/nbirillo/coding-assistant-server/wiki/API:-Task#add-new-language).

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
	"descriptions": [
		{
			"language": "en",
			"info": {
				"profile": {
					"age": "Age",
					"experience": "Programming experience",
					"country": "Country"
				},
				"actions": {
					"returnToProfile": "Return to profile",
					"returnToTasks": "Return to the tasks",
					"startNewTask": "Start to solve a new task",
					"finishWork": "Finish work",
					"chooseTask": "Choose a task",
					"sendSolution": "Send the solution"
				},
				"task": {
					"name": "Task name",
					"input": "Input data",
					"output": "Output data"
				},
				"finalScreen": {
					"header": "Great job!",
					"notification": "Do not forget to remove the plugin"
				}
			}
		},
		{
			"language": "ru",
			"info": {
				"profile": {
					"age": "Возраст",
					"experience": "Опыт программирования",
					"country": "Страна"
				},
				"actions": {
					"returnToProfile": "Вернуться к профилю",
					"returnToTasks": "Вернуться к задачам",
					"startNewTask": "Выбрать новую задачу",
					"finishWork": "Закончить работу",
					"chooseTask": "Выберите задачу",
					"sendSolution": "Отправить решение"
				},
				"task": {
					"name": "Название задачи",
					"input": "Входные данные",
					"output": "Выходные данные"
				},
				"finalScreen": {
					"header": "Отличная работа!",
					"notification": "Не забудьте удалить плагин"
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
