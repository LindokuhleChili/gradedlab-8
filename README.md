Task Tracker App

Features

Add new tasks
Mark tasks as complete/incomplete by tapping checkbox or task text
Delete tasks with trash icon
strikethrough text
Scrollable task list

How to Run

Install dependencies
 npm install

Start the Expo development server
   expo start

Start on Web if mobile is giving problems
   (i had an issue of it not working on my ios even tho the sdk version is 54, it works perfectly if you press w (web)
   )

Use Expo Go app on your phone

State Management
tasks: Array of task objects with id, text, and done properties
taskText: Current input text for new tasks

Functions
addTask(): Adds new task to the list
toggleTask(id) (toooooggle ;)): Toggles task completion status
deleteTask(id): Removes task from list