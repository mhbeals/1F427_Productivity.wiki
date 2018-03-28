## Database

The database for the application is stored in a SQLite database.  It contains the following tables:

*Task*
+ task_text: The string entered by users of their task name
+ state: Switch (int) on the status of a task, new, continuing or ended
+ quantifier: A number indicating a length of time or quantity of work 
+ unit: A predefined list (int) of units for the quantifier
+ emoji: A reference (int) to the allowed emoji table
+ timestamp: The date and time the task was entered
+ user_id: The user's id
    
*Emoji*
+ emoji_code: The unicode for the emoji chosen

*Unit*
+ unit_text: The text of the unit types