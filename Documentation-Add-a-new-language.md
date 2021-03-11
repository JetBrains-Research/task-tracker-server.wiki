## Description

Available languages (in the default configuration):

- **en** - English
- **ru** - Russian

To add a new language to do it for the following models:
1. [Task](#task)
2. [Settings](#settings)
3. [Gender](#gender)
4. [Country](#country)
5. [Experience](#experience)

**Note**: after adding a new language when creating models, you need to specify information for this language.

## Task

To add _a new language_ to do the following steps:

1. Add a new language to the `LANGUAGES` variable from the [const file](https://github.com/nbirillo/coding-assistant-server/blob/master/consts/consts.js).
2. Add a new language to the Task model from the [task model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/task/task.js). For example:
 ```
 de: { type: Schema.ObjectId, ref: 'TaskDescription' }
 ``` 
where `de` is a key for the new language.

## Settings

To add _a new language_ to do the following steps:

1. Add a new language to the `LANGUAGES` variable from the [const file](https://github.com/nbirillo/coding-assistant-server/blob/master/consts/consts.js).
2. Add a new language to the Settings model from the [settings model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/settings/settings.js). For example:
 ```
 de: { type: Schema.ObjectId, ref: 'SettingsDescription' }
 ``` 
where `de` is a key for the new language.

## Gender

To add _a new language_ to do the following steps:

1. Add a new language to the `LANGUAGES` variable from the [const file](https://github.com/nbirillo/coding-assistant-server/blob/master/consts/consts.js).
2. Add a new language to the Gender model from the [gender model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/consts-lists/gender.js). For example:
 ```
 de: { type: String },
 ``` 
where `de` is a key for the new language.

## Country

1. Add a new language to the `LANGUAGES` variable from the [const file](https://github.com/nbirillo/coding-assistant-server/blob/master/consts/consts.js).
2. Add a new language to the Country model from the [country model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/consts-lists/country.js). For example:
 ```
 de: { type: String },
 ``` 
where `de` is a key for the new language.

## Experience

1. Add a new language to the `LANGUAGES` variable from the [const file](https://github.com/nbirillo/coding-assistant-server/blob/master/consts/consts.js).
2. Add a new language to the Experience model from the [experience model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/consts-lists/experience.js). For example:
 ```
 de: { type: String },
 ``` 
where `de` is a key for the new language.