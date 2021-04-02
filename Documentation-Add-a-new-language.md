# Set up interface languages

In the default configuration, the following languages are available:

- **en** - English
- **ru** - Russian

**To add a new language**

1. Specify a key for the language in the `LANGUAGES` variable from the [const file](https://github.com/nbirillo/coding-assistant-server/blob/master/consts/consts.js). 
```   
const LANGUAGES = ['en', 'ru', 'de'];
```
In this example, `de` stands for the newly added German language and should be replaced by an appropriate key.

2. Add the following line for the new language to the Task model in the [task model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/task/task.js). 
 ```
 de: { type: Schema.ObjectId, ref: 'TaskDescription' }
 ``` 

3. Add the following line for the new language to the Settings model in the [settings model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/settings/settings.js).
 ```
 de: { type: Schema.ObjectId, ref: 'SettingsDescription' }
 ``` 

4. Add the following line for the new language  to the Gender model in the [gender model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/consts-lists/gender.js). 
 ```
 de: { type: String },
 ``` 

5. Add the following line for the new language to the Country model in the [country model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/consts-lists/country.js). 
 ```
 de: { type: String },
 ```

6. Add the following line for the new language to the Experience model in the [experience model file](https://github.com/nbirillo/coding-assistant-server/blob/master/models/consts-lists/experience.js). 
 ```
 de: { type: String },
 ``` 
7. Add texts in the new language to the following models using TaskTracker API or config files:
- [[`/task`|API-Task]]
- [[`/data-item`|API-Data-item]]
- [[`/activity-tracker-item`|API-Activity-tracker-item]]
- [[`/settings`|API-Settings]]
- [[`/gender`|API-Gender]]
- [[`/country`|API-Country]]
