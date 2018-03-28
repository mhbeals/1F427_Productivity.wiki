## Database

The database for the application is stored in a server-side SQLite database.  It contains the following tables:

*Task*
+ task_text: The string entered by users of their task name
+ state: Switch (int) on the status of a task, new (0), continuing (1) or ended (2)
+ quantifier: A number indicating a length of time or quantity of work 
+ unit: A predefined list (int) of units for the quantifier
+ emoji: A reference (int) to the allowed emoji table
+ timestamp: The date and time the task was entered
+ user_id: The user's id
    
*Emoji*
+ emoji_code: The unicode for the emoji chosen
+ group: The type of the emoji (0: happy, 1: not so happy, 2: working/thinking, 3: fun!)
+ name: The 'human readable' name for the emoji

Emojis types are populated using a JSON structure (fixtures/emojis.json)

*Unit*
+ unit_text: The text of the unit types

The different unit types available to users are held in a YAML structure (fixtures/units.yaml)