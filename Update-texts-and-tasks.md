You can change the exact wordin of texts that appear in your users' plugins, add survey options and problem-solving tasks. Respective configuration files are stored in [/configs/task-tracker-sources/](https://github.com/JetBrains-Research/task-tracker-server/tree/master/configs/task-tracker-sources).

**Note**: If you want to add texts in a _new_ interface language, first complete the steps in [[Set up interface languages|Add-a-new-language]].

1. To change the list of countries available in the user survey, edit [countries.js](https://github.com/JetBrains-Research/task-tracker-server/blob/master/configs/task-tracker-sources/countries.js) or use the [[`country`|API-Country]] endpoint.

2. To change the system messages that appear in the plugins, edit [dialog-texts.js](https://github.com/JetBrains-Research/task-tracker-server/blob/master/configs/task-tracker-sources/dialog-texts.js).

3. To change the list of genders available in the user survey, edit [genders.js](https://github.com/JetBrains-Research/task-tracker-server/blob/master/configs/task-tracker-sources/genders.js) or use the [[`gender`|API-Gender]] endpoint.

**Note**: The maximum number of genders that can be used in the user survey is six.

4. To change the texts that appear in UI panels, edit [settings.js](https://github.com/JetBrains-Research/task-tracker-server/blob/master/configs/task-tracker-sources/settings.js) or use the [[`settings`|API-Settings]] endpoint. 

5. To add, remove, or change the descriptions of the programming tasks available to your users, edit [tasks.js](https://github.com/JetBrains-Research/task-tracker-server/blob/master/configs/task-tracker-sources/tasks.js) or use the [[`task`|API-Task]] endpoint.

**Note**: The maximum number of objects with inputs and outputs per task is three.

6. After editing above config files, re-generate the database for the [TaskTracker plugin](https://github.com/JetBrains-Research/task-tracker-plugin) by sending the `POST` request to `<path_to_your_server>/api/database-generator/task-tracker`.

New texts will appear in plugins after the users reopen the IDE.

**Note**: The default `<path_to_your_server>` is `localhost:3000`.
