## Description

Available languages:

- **en** - English
- **ru** - Russian

To add a new language to do it for the following models:
1. [Task](#task)
2. [Settings](#settings)
3. [Gender](#gender)
4. [Country](#country)
5. [Experience](#experience)

## Task

To add _a new language_ to do the following steps:

1. Add a new language to the `LANGUAGES` variable from the [const file](https://github.com/nbirillo/coding-assistant-server/blob/master/consts/consts.js).
2. Add a new language to the Task model from the [task model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/task/task.js). For example:
 ```
 de: { type: Schema.ObjectId, ref: 'TaskDescription' }
 ``` 

## Settings

To add _a new language_ to do the following steps:

1. Add a new language to the `LANGUAGES` variable from the [const file](https://github.com/nbirillo/coding-assistant-server/blob/master/consts/consts.js).
2. Add a new language to the Settings model from the [settings model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/settings/settings.js). For example:
 ```
 de: { type: Schema.ObjectId, ref: 'SettingsDescription' }
 ``` 

## Gender

To add _a new language_ to do the following steps:

1. Add a new language to the `LANGUAGES` variable from the [const file](https://github.com/nbirillo/coding-assistant-server/blob/master/consts/consts.js).
2. Add a new language to the Gender model from the [gender model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/consts-lists/gender.js). For example:
 ```
 de: {type: String},
 ``` 

## Country

1. Add a new language to the `LANGUAGES` variable from the [const file](https://github.com/nbirillo/coding-assistant-server/blob/master/consts/consts.js).
2. Add a new language to the Country model from the [country model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/consts-lists/country.js). For example:
 ```
 de: {type: String},
 ``` 

## Experience

1. Add a new language to the `LANGUAGES` variable from the [const file](https://github.com/nbirillo/coding-assistant-server/blob/master/consts/consts.js).
2. Add a new language to the Experience model from the [experience model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/consts-lists/experience.js). For example:
 ```
 de: {type: String},
 ``` 