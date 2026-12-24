REMINDME - SMART DAILY TASK & REMINDER SYSTEM
=============================================

FILES
-----

index.html
Login, registration, dashboard, Add Task, My Tasks,
Notifications, Profile and browser reminder logic.

style.css
Website styling and responsive design.

main.c
C local web server and DSA demonstrations.

data/
Text files reserved for project data and future C file storage.


REQUIREMENTS
------------

1. Windows 10 or Windows 11.
2. GCC compiler (MinGW-w64).
3. VS Code.
4. A web browser.


HOW TO RUN
----------

1. Open the RemindMe folder in VS Code.

2. Open Terminal > New Terminal.

3. Compile the C program:

   gcc main.c -o remindme.exe -lws2_32

4. Start the server:

   .\remindme.exe

5. Open this address in your browser:

   http://localhost:8080

6. Keep the terminal window open while using the website.

7. Stop the server by pressing Ctrl+C.


PROJECT FEATURES
----------------

1. Login and create account.
2. Dashboard with task counts.
3. Add Task form.
4. Medication fields appear inside Add Task when
   Medication is selected.
5. Medication and normal tasks appear together
   under My Tasks.
6. Complete and delete tasks.
7. Search and filter tasks.
8. Notifications for upcoming, due-soon and overdue tasks.
9. Medication voice reminders using browser speech synthesis.
10. Update profile name and email.


DSA CONCEPTS DEMONSTRATED IN C
------------------------------

1. Linked List
2. Queue
3. Stack
4. Linear Search
5. Insertion Sort


IMPORTANT NOTES
---------------

1. This version stores demo account and task data in
   the browser's localStorage.

2. The data files in the data folder are placeholders.
   They are not yet connected to C-based data storage.

3. This is a college mini-project demonstration,
   not a production login system.

4. Passwords are not securely hashed. Do not use
   real or private passwords.

5. Browser voice alerts require the website to remain
   open, the device to be awake, and browser speech
   and notification permissions to be available.

6. Voice reminders cannot be guaranteed if the browser
   is closed or the computer is asleep.

7. The website is available on your computer at
   localhost while the C server is running.

8. It is not public internet hosting.s