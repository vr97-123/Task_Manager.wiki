Welcome to the Task_Manager wiki!

The program "task_manager.py" is designed to assist a small business in managing tasks assigned to each member of the team. It works with two text files: "user.txt" and "tasks.txt". The "user.txt" file stores the username and password for each user that has permission to use the program, while "tasks.txt" stores a list of all the tasks that the team is working on.

Upon running the program, the user will be prompted to enter a username and password to login. If the entered credentials are not valid, the user will be repeatedly asked to enter valid credentials. Upon successful login, the user will be presented with a menu with the following options:

'r': To register a user, the user will be prompted to enter a new username and password and to confirm the password. If the confirmation matches the entered password, the username and password will be written to "user.txt".

'a': To add a task, the user will be prompted to enter the username of the person the task is assigned to, the title of the task, a description of the task, and the due date of the task. The task information will be written to "tasks.txt" with the current date as the date of assignment and "No" as the value indicating completion.

'va': To view all tasks, the information for each task will be displayed on the screen in an easy-to-read format.

'vm': To view the tasks assigned to them, only the tasks assigned to the currently logged-in user will be displayed in a user-friendly, easy-to-read manner.

This program will help the small business to keep track of tasks assigned to each team member and keep the information organized and easily accessible.