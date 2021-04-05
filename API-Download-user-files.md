You can download user files from the database to your current workstation. Send the `GET` request to `http://localhost:3000/api/data/download`.

The data is organized as follows: every user has a separate folder which contains folders with all tasks the user has completed so far.
The folder per task contains 1 ActivityTracker log with user actions and 1 or several TaskTracker files with solution snapshots.

<img src="./images/Data-downloading-pipeline.png" width="700">
